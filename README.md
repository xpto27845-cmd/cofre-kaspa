# Cofre Kaspa

[Português do Brasil](README.pt-BR.md)

How much KAS could someone spend if they got hold of my unlocked phone? This [SilverScript prototype](cofre.sil) explores that question.

**[Try the live demo ↗](https://xpto27845-cmd.github.io/cofre-kaspa/?lang=en)** · No download, login or wallet connection required.

> **Simulation only.** All funds and signatures are fictional. The contract is unaudited and hasn't been tested with transactions. **Never send real KAS to this prototype.**

[![A phone requests approval for 150 KAS and a simulated offline signer shows the payment for review](interface/preview.svg)](https://xpto27845-cmd.github.io/cofre-kaspa/?lang=en)

## Motivation

I'd like to make small payments from my phone and keep the master key offline. If I lose my phone, I want to replace the phone key and keep the balance in the vault.

I'm a Kaspa user. I'm not a developer or a builder. I described how I'd like the wallet to work and tried the flows in a browser. I used AI (Codex) to write the contract, demo and documentation. I'm learning through *vibe coding* and would appreciate feedback from people who work on Kaspa.

## What do I choose when I create my vault?

**I decide how much my phone can spend on its own, how long the vault must stay inactive before the budget can reset, and which address receives emergency funds.** I also choose the maximum fee per transaction.

| My choice | Demo example |
| --- | --- |
| Phone spending limit | 100 KAS, including payment fees |
| Inactivity period before a reset | 24 hours |
| Emergency address | One address labeled “Emergency wallet” |
| Maximum fee per transaction | 0.001 KAS |

I could choose **50 KAS and 48 hours** for another vault. The demo uses the values above and never asks for a real address. In this prototype, these choices stay fixed for the life of the vault. I can replace the phone key without changing the rules.

## How does emergency recovery work?

If I lose my phone and want to withdraw everything, **all I need is the offline master key**. I can recover the funds immediately, even if the phone has spent its entire budget. The waiting period only applies to resetting the phone budget.

The full balance minus the fee goes **only to the address I chose when I created the vault**. I can check the destination during recovery, but I can’t change it. Recovery closes the vault.

## Who signs each transaction?

The phone’s hot key can never empty the vault on its own, even within budget.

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

[Open the simulator](https://xpto27845-cmd.github.io/cofre-kaspa/?lang=en). Choose a scenario or **Explore on my own**. Use **How it works** to reopen the guide. Each new scenario starts over. Switching languages keeps your current progress.

| Scenario | What to try |
| --- | --- |
| Everyday payment | Send 80 KAS and tap **Done**. You have 19.999 KAS left in the budget after the 0.001 KAS fee. |
| Second signature | Request approval for 150 KAS. Tap **Scan** on the signer. Try **Reject**, or **Approve** and then **Scan signed QR** on the phone. |
| Budget reset | An 80 KAS payment is already recorded. Check whether 30 KAS needs approval before and after tapping **+24 h**. |
| Lost phone | Replace the hot key after an 80 KAS payment. The new key has 19.999 KAS left to spend. |
| Emergency recovery | On the signer, check the sample destination (“Emergency wallet”) and tap **Recover all**. The vault closes and the emergency wallet receives 999.999 KAS. |

On a phone, scroll down to see the simulated signer.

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

<details>
<summary>Early project history</summary>

- [`f84c34f`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/f84c34fe26e9660724ad1f8c45eeae5c2e8ee8d5) Document the Cofre Kaspa prototype
- [`3b2e34b`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/3b2e34be459701f3e11782ef87304a2e4e743194) Add the SilverScript contract and vault simulator
- [`862c4fb`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/862c4fbf0789448b5690c10111d06d6e94eb7915) Label Cofre Kaspa as a prototype
- [`f10b266`](https://github.com/xpto27845-cmd/cofre-kaspa/commit/f10b26640363b4ce4909076b4fe7c4638d6434d0) Document how AI helped with development

</details>
