# Cofre Kaspa

How much KAS could someone spend if they got hold of my unlocked phone? This [SilverScript prototype](cofre.sil) explores that question.

**[Try the live demo ↗](https://xpto27845-cmd.github.io/cofre-kaspa/)** · No download, login or wallet connection required.

> **Simulation only.** All funds and signatures are fictional. The contract is unaudited and hasn't been tested with transactions. **Never send real KAS to this prototype.**

[![A phone requests approval for 150 KAS and a simulated offline signer shows the payment for review](interface/preview.svg)](https://xpto27845-cmd.github.io/cofre-kaspa/)

## Motivation

I'd like to make small payments from my phone and keep the master key offline. If I lose my phone, I want to replace the phone key and keep the balance in the vault.

I'm a Kaspa user. I'm not a developer or a builder. I described how I'd like the wallet to work and tried the flows in a browser. I used AI (Codex) to write the contract, demo and documentation. I'm learning through *vibe coding* and would appreciate feedback from people who work on Kaspa.

## Spending rules

The example gives the phone's hot key a **100 KAS budget**, including payment fees. Emptying the vault always requires the master key, even within budget.

| What I want to do | Required signatures | Intended result |
| --- | --- | --- |
| Pay from my phone | Hot | Stay within the remaining budget and return change to the vault. |
| Go over budget | Hot + master | Approve this payment only. No budget remains for the hot key until reset. |
| Replace a lost phone | Master | Replace the hot key and preserve the amount already spent. |
| Recover funds immediately | Master | Send the full balance minus the fee to one address chosen at setup. |

**When does the budget reset?** The demo allows a fresh budget after 24 hours without vault activity. A payment or key replacement restarts the wait. If I pay every 12 hours, the budget won't refill at midnight. If I lose the phone and leave its key active, it could spend again after the wait.

**What am I trusting?** The master key can replace the hot key on its own. Whoever controls the master key can therefore control both keys. If I lose access to the master key, I also lose the emergency recovery option. The budget applies to one vault UTXO, so separate vaults have separate budgets.

## Questions for review

- For wallet builders, would a budget that refills gradually work better for everyday payments?
- If I use the full budget, wait 24 hours and replace my phone before spending again, the new key starts with **0 KAS available**. [`rotateHot`](cofre.sil) preserves the old counter and restarts the wait. Should a key replacement also allow a reset once the wait has elapsed?

## Try the demo

[Open the simulator](https://xpto27845-cmd.github.io/cofre-kaspa/) and try a payment that needs both keys. On a small screen, scroll down to see the offline signer.

1. On the phone, tap **Send KAS** with **80** selected. After the simulated 0.001 KAS fee, **19.999 KAS** remains in the budget.
2. Tap **Done**, choose **30** and tap **Request approval**. The phone can't authorize that payment alone.
3. On the simulated signer, tap **Scan** and check the recipient, amount, fee and change. Try **Reject** to leave the balance unchanged, or **Approve** and then **Scan signed QR** on the phone to finish.
4. Try **+24 h** for a fresh budget, **Keys** to replace the phone key or **Recovery** to move all remaining funds to the preset wallet.

[View the simulator source](interface/dist/index.html) on GitHub. To run it offline, select **Download raw file** and open the saved HTML file in your browser.

The offline device is an independent mockup inspired by [KasSigner](https://kassigner.org/). There is no affiliation or hardware integration. Both screens run in the same HTML file. JavaScript simulates the rules and QR exchange without executing the contract, accessing a camera, connecting to hardware or signing transactions.

<details>
<summary>For developers · Contract state, compilation and test coverage</summary>

[`SpendingVault`](cofre.sil) consumes one input. Each partial payment creates one successor vault output carrying the active `hot` key and the `used` counter.

- `spend` counts the payment and fee. A reset requires `this.ageDaa >= resetDaa` and an explicit reset flag. The hot key alone can't close the vault.
- `approve` requires both signatures. If change remains, the new counter is capped at the limit.
- `rotateHot` changes the hot key and carries forward `used`.
- `emergency` requires a single output to the preset P2PK destination.

The [sample arguments](examples/args-teste.json) use publicly known test keys, a 100 KAS limit, a wait of 864,000 DAA units and a maximum fee of 0.001 KAS (100,000 sompi). The demo uses that maximum as a fixed fee. Its 24-hour clock is a simplification of the contract's DAA-based wait.

### Compile

With [`silverc` from the v1.0.2 release](https://github.com/kaspanet/silverscript/releases/tag/v1.0.2) on your PATH, run this command from the repository root.

```sh
silverc cofre.sil --constructor-args examples/args-teste.json -o cofre-teste.json
```

### Test coverage

The example compiles with the command above. The browser simulation was tested separately. The sample keys are for compilation only. Transaction tests still need to cover the reset boundary, overspending, replaced keys and a changed emergency destination.

</details>
