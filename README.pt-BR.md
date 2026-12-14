# Cofre Kaspa

[English](README.md)

Quanto alguém conseguiria gastar se pegasse meu celular desbloqueado? Essa pergunta me levou a imaginar este [protótipo em SilverScript](cofre.sil).

**[Abrir o simulador ↗](https://xpto27845-cmd.github.io/cofre-kaspa/?lang=pt)** · Sem download, login ou conexão com carteira.

> **Apenas simulação.** O saldo e as assinaturas são fictícios. O contrato ainda não foi auditado nem testado com transações. **Nunca envie KAS reais para este protótipo.**

[![O celular pede aprovação para 150 KAS e o assinador simulado mostra o pagamento para conferência](interface/preview.pt-BR.svg)](https://xpto27845-cmd.github.io/cofre-kaspa/?lang=pt)

## Por que pensei nisso

Quero pagar pequenas despesas com KAS pelo celular e manter a chave mestre offline. Se eu perder o aparelho, quero trocar a chave do celular e manter o saldo no cofre.

Sou usuário da Kaspa. Não sou desenvolvedor nem builder. Descrevi como gostaria de usar a carteira e experimentei os fluxos no navegador. Usei IA (Codex) para escrever o contrato, o simulador e a documentação. Estou aprendendo com *vibe coding* e gostaria de ouvir quem trabalha com Kaspa.

## O que eu escolho ao criar o cofre?

**Eu decido quanto o celular pode gastar sozinho, quanto tempo o cofre precisa ficar sem movimentação para repor o limite e qual endereço recebe o resgate.** Também escolho a taxa máxima por transação.

| Minha escolha | Exemplo do simulador |
| --- | --- |
| Limite de gasto do celular | 100 KAS, incluindo as taxas dos pagamentos |
| Tempo sem movimentação para repor o limite | 24 horas |
| Endereço de emergência | Um único endereço, identificado como “Carteira de emergência” |
| Taxa máxima por transação | 0,001 KAS |

Eu poderia escolher, por exemplo, **50 KAS e 48 horas** para outro cofre. O simulador já vem com os valores da tabela e não pede um endereço real. Neste protótipo, essas escolhas ficam fixas depois da criação. Posso trocar a chave do celular sem mudar as regras.

## Como funciona o resgate de emergência?

Se eu perder o celular e quiser retirar tudo, **basta a chave mestre offline**. Posso resgatar na hora, mesmo que já tenha gasto todo o limite. A espera vale apenas para repor o limite do celular.

O saldo inteiro, descontada a taxa, vai **somente para o endereço que escolhi ao criar o cofre**. Na hora do resgate, posso conferir o destino, mas não posso trocá-lo. O resgate fecha o cofre.

## Quem assina cada operação?

A chave do celular (hot) nunca pode esvaziar o cofre sozinha, mesmo dentro do limite.

| O que quero fazer | Quem assina | Resultado esperado |
| --- | --- | --- |
| Pagar pelo celular | Hot | O valor e a taxa cabem no limite restante. O troco volta ao cofre. |
| Gastar acima do limite | Hot e mestre | As duas chaves aprovam esse pagamento. O limite disponível da hot fica zerado até a próxima reposição. |
| Substituir o celular perdido | Mestre | A nova chave herda o valor já gasto. |
| Resgatar imediatamente | Mestre | Todo o saldo, descontada a taxa, vai para o endereço escolhido na criação do cofre. |

**Quando o limite volta?** A simulação permite repor o limite após 24 horas sem movimentação. Cada pagamento ou troca de chave reinicia a espera. Se eu pagar a cada 12 horas, o limite não volta à meia-noite. Se eu perder o celular e deixar a chave ativa, ela poderá gastar novamente após a espera.

**O que preciso proteger?** A chave mestre pode substituir a hot sozinha. Quem controla a mestre pode, portanto, controlar as duas. Se eu perder o acesso à mestre, perco também a opção de resgate de emergência. O limite se aplica a uma única saída do cofre (UTXO). Cofres separados têm limites separados.

## Perguntas para a comunidade

- Para o uso no dia a dia, seria melhor repor o limite aos poucos?
- Se eu gastar todo o limite, esperar 24 horas e trocar o celular antes de pagar novamente, a nova chave começa com **0 KAS disponíveis**. A função [`rotateHot`](cofre.sil) preserva o contador anterior e reinicia a espera. A troca de chave deveria permitir a reposição quando a espera já terminou?

## Como testar

[Abra o simulador](https://xpto27845-cmd.github.io/cofre-kaspa/?lang=pt). Escolha um cenário ou toque em **Explorar livremente**. Para voltar ao guia, use **Como funciona** ou o botão **?** no celular. Cada novo cenário reinicia a simulação. Trocar o idioma preserva o teste em andamento.

| Cenário | O que testar |
| --- | --- |
| Pagamento comum | Envie 80 KAS e toque em **Concluir**. Com a taxa de 0,001 KAS, sobram 19,999 KAS do limite. |
| Segunda assinatura | Peça aprovação para 150 KAS. Toque em **Ler QR** no assinador. Teste **Recusar** ou escolha **Aprovar** e depois **Ler QR assinado** no celular. |
| Reposição do limite | O cenário já inclui um pagamento de 80 KAS. Confira se 30 KAS exigem aprovação antes e depois de tocar em **+24 h**. |
| Celular perdido | Troque a chave após um pagamento de 80 KAS. A nova hot mantém os 19,999 KAS disponíveis. |
| Resgate de emergência | No assinador, confira o destino de exemplo (“Carteira de emergência”) e toque em **Resgatar tudo**. O cofre fecha e a carteira de emergência recebe 999,999 KAS. |

No celular, role para baixo para ver o assinador simulado.

[Veja o código do simulador](interface/dist/index.html) no GitHub. Para usá-lo offline, selecione **Download raw file** e abra o HTML salvo no navegador.

A tela do assinador é uma representação independente inspirada no [KasSigner](https://kassigner.org/). Não há afiliação nem integração com o dispositivo. As duas telas rodam em um único HTML. O JavaScript simula as regras e a troca de QR sem executar o contrato, usar a câmera ou assinar transações.

<details>
<summary>Para desenvolvedores · Estado do contrato, compilação e testes</summary>

O contrato [`SpendingVault`](cofre.sil) consome uma entrada. Cada pagamento parcial cria uma saída sucessora com a chave ativa `hot` e o contador `used`.

- `spend` contabiliza o valor enviado e a taxa. A reposição exige `this.ageDaa >= resetDaa` e a opção de reiniciar o contador. A hot sozinha não pode fechar o cofre.
- `approve` exige as duas assinaturas. Se houver troco, o contador fica limitado ao teto de gastos.
- `rotateHot` troca a hot e mantém o contador `used`.
- `emergency` exige uma única saída para o destino P2PK predefinido.

Os [parâmetros de exemplo](examples/args-teste.json) usam chaves de teste conhecidas, limite de 100 KAS, espera de 864.000 unidades DAA e taxa máxima de 0,001 KAS (100.000 sompi). O simulador usa essa taxa fixa. O relógio de 24 horas simplifica a espera medida em DAA no contrato.

### Compilação

Com o [`silverc` da versão 1.0.2](https://github.com/kaspanet/silverscript/releases/tag/v1.0.2) no PATH, execute este comando na raiz do repositório.

```sh
silverc cofre.sil --constructor-args examples/args-teste.json -o cofre-teste.json
```

### Testes

O exemplo compila com o comando acima. O simulador foi testado separadamente no navegador. As chaves do exemplo servem apenas para compilação. Ainda faltam testes com transações para validar o momento da reposição, a recusa de gastos acima do limite, o bloqueio de chaves substituídas e a rejeição de um destino de emergência diferente.

</details>

<details>
<summary>Primeiros commits do projeto</summary>

- [`f84c34f`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/f84c34fe26e9660724ad1f8c45eeae5c2e8ee8d5) Documenta o protótipo do Cofre Kaspa
- [`3b2e34b`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/3b2e34be459701f3e11782ef87304a2e4e743194) Adiciona contrato SilverScript e simulador do cofre
- [`862c4fb`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/862c4fbf0789448b5690c10111d06d6e94eb7915) Identifica o Cofre Kaspa como protótipo
- [`f10b266`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/f10b26640363b4ce4909076b4fe7c4638d6434d0) Documenta o uso de IA no desenvolvimento

</details>
