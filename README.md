# Cofre Kaspa

Protótipo de uma carteira Kaspa com orçamento de gastos para a chave do dia a dia, aprovação por uma chave mestre offline e resgate imediato para um endereço de emergência predefinido.

## Como este projeto está sendo desenvolvido

Estou desenvolvendo este protótipo com IA, em um processo de *vibe coding*. Eu defino a ideia e as regras do cofre, experimento os fluxos no navegador e dou feedback. Uso o Codex para me ajudar a escrever o contrato e a interface, documentar as decisões e executar verificações. Estou aprendendo sobre SilverScript e desenvolvimento de software ao longo do projeto.

O código gerado com apoio de IA ainda precisa de revisão técnica e validação com transações antes de uso com KAS reais.

## Como funciona

O saldo fica em uma saída do cofre (UTXO). Cada movimentação parcial cria uma nova saída com as mesmas regras e o estado atualizado. O contrato controla quais chaves podem gastar e para onde cada movimentação pode enviar o saldo.

| Ação | Assinaturas | Regra |
| --- | --- | --- |
| Gasto comum | Hot | Valor e taxa contam no orçamento acumulado. O troco volta ao cofre. |
| Gasto aprovado | Hot e cold mestre | As duas chaves assinam a transação. O gasto é contabilizado até o limite e o troco, se houver, volta ao cofre. |
| Troca da hot | Cold mestre | Instala uma nova chave hot, preserva o orçamento usado e mantém o saldo no cofre, descontada a taxa. |
| Resgate de emergência | Cold mestre | Pode ser acionado sem espera. O saldo, descontada a taxa, só pode ir ao endereço fixado na criação do cofre. |

O protótipo repõe o orçamento após um intervalo de inatividade do cofre, medido pelo [DAA da Kaspa](https://docs.kaspa.org/programmability/silverscript). A simulação usa 24 horas. Qualquer movimentação que recrie a saída do cofre, inclusive a troca da hot, reinicia a contagem.

## Experimente no navegador

Abra [interface/dist/index.html](interface/dist/index.html) como arquivo local no navegador. A interface funciona com saldo fictício.

1. Simule um saque de 80 KAS. A tela mostra o orçamento que sobrou, com a taxa descontada do limite.
2. Tente um saque de 30 KAS. Marque **Simular aprovação da cold** para aprovar o valor que excede o orçamento.
3. Use **Simular troca da hot** e confira o nome da nova chave e o orçamento restante.
4. Clique em **Simular resgate** para enviar o saldo fictício à carteira de emergência.

## Código e compilação

- [cofre.sil](cofre.sil) contém o contrato SilverScript.
- [interface/dist/index.html](interface/dist/index.html) contém o simulador em HTML, CSS e JavaScript.
- [examples/args-teste.json](examples/args-teste.json) contém parâmetros e **chaves públicas de teste conhecidas**. Use esse arquivo apenas para compilação de laboratório.

Com o compilador oficial [silverc v1.0.2](https://github.com/kaspanet/silverscript/releases/tag/v1.0.2), na raiz do repositório:

```sh
silverc cofre.sil --constructor-args examples/args-teste.json -o cofre-teste.json
```

Os valores do contrato são em sompi. O exemplo usa um limite de 100 KAS, intervalo de 864.000 unidades DAA e teto de taxa de 0,001 KAS. A taxa fictícia do simulador é 0,01 KAS.

## Estado do projeto

O contrato compila e os fluxos do simulador foram exercitados no navegador. Falta validar o contrato com transações, incluindo as recusas por excesso de limite, chave antiga e alteração do endereço de emergência. A integração com o KasSigner/M5Stack também está pendente. O projeto está em fase de protótipo, sem lançamento. Se publicarmos uma primeira versão numerada para testes, usaremos a série `0.x`, conforme o [Versionamento Semântico](https://semver.org/lang/pt-BR/).
