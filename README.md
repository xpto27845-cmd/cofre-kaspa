# Cofre Kaspa

A [SilverScript](cofre.sil) experiment in limiting how much KAS a phone can spend without a second signature.

> **For discussion only.** The [browser demo](#try-the-demo) uses simulated funds. The contract is unaudited and hasn't been tested with transactions. Please don't use real KAS.

[![A phone requests approval for 150 KAS and a simulated offline signer shows the payment for review](interface/preview.svg)](#try-the-demo)

## Motivation

I'd like to pay with KAS from my phone. If I lose it, I want to know how much someone could spend before I replace the key.

I'm a Kaspa user. I'm not a developer or a builder. I described how I'd like the wallet to work and tried the flows in a browser. I used AI (Codex) to write the contract, demo and documentation. I'm learning through *vibe coding* and would appreciate feedback from people who work on Kaspa.

## Spending rules

The example gives the phone's hot key a **100 KAS budget**, including fees. I keep the master key offline.

| What I want to do | Required signatures | Intended result |
| --- | --- | --- |
| Pay from my phone | Hot | Stay within the remaining budget and return change to the vault. |
| Go over budget | Hot + master | Approve this payment only. The spending limit stays the same. |
| Replace a lost phone | Master | Replace the hot key and preserve the amount already spent. |
| Recover funds immediately | Master | Send the full balance minus the fee to one address chosen at setup. |

**When does the budget reset?** The demo allows a fresh budget after 24 hours without vault activity. A payment or key replacement restarts the wait. If I pay every 12 hours, the budget won't refill at midnight. If I lose the phone and leave its key active, it could spend again after the wait.

**What am I trusting?** The master key can replace the hot key on its own. The design assumes the master key stays safe. The budget applies to one vault UTXO, so separate vaults have separate budgets.

## Questions for review

- For wallet builders, would a budget that refills gradually work better for everyday payments?
- For SilverScript reviewers, if the wait has elapsed and I replace my phone before making another payment, should the new key inherit the old spending counter? [`rotateHot`](cofre.sil) currently preserves it and restarts the wait.

## Try the demo

[Download the ZIP](https://github.com/xpto27845-cmd/cofre-kaspa/archive/refs/heads/main.zip), unzip it and open **`interface/dist/index.html`** in your browser. To get just the [HTML file](interface/dist/index.html), choose **Download raw file** on GitHub. No installation required.

1. On the phone, tap **Send KAS** with **80** selected. After the 0.01 KAS fee, the budget has **19.99 KAS** left.
2. Tap **Done**, choose **30** and tap **Request approval**. The phone can't authorize that payment alone.
3. On the simulated signer, tap **Scan** and check the recipient, amount, fee and change. Try **Reject** to leave the balance unchanged, or **Approve** and then **Scan signed QR** on the phone to finish.
4. Try **+24 h** for a fresh budget, **Keys** to replace the phone key or **Recovery** to move all remaining funds to the preset wallet.

The master device design is inspired by [KasSigner](https://kassigner.org/). Both screens run in the same HTML file. JavaScript simulates the rules and QR exchange without executing the contract, accessing a camera, connecting to hardware or signing transactions.

<details>
<summary>For developers · Contract state, compilation and test coverage</summary>

[`SpendingVault`](cofre.sil) consumes one input. Each partial payment creates one successor vault output carrying the active `hot` key and the `used` counter.

- `spend` counts the payment and fee. A reset requires `this.ageDaa >= resetDaa` and an explicit reset flag. The hot key alone can't close the vault.
- `approve` requires both signatures. If change remains, the new counter is capped at the limit.
- `rotateHot` changes the hot key and carries forward `used`.
- `emergency` requires a single output to the preset P2PK destination.

The [sample arguments](examples/args-teste.json) use known test keys, a 100 KAS limit, a wait of 864,000 DAA units and a maximum fee of 0.001 KAS. The demo uses a separate simulated fee of 0.01 KAS.

### Compile

From the repository root with [`silverc`](https://github.com/kaspanet/silverscript#running-silverc) on your path, run

```sh
silverc cofre.sil --constructor-args examples/args-teste.json -o cofre-teste.json
```

### Test coverage

A local compilation produced a `SpendingVault` artifact. The demo flows were exercised separately. Transaction tests still need to cover the reset boundary, overspending, replaced keys and a changed emergency destination. There is no KasSigner or M5Stack integration.

</details>
