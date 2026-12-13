# Cofre Kaspa

*How much KAS could someone spend if they got hold of my unlocked phone?*

I'm a Kaspa user. I'm not a developer or a builder. I just wanted to show how I'd like to use KAS day to day and hear what the community thinks. *Cofre* means *vault* in Portuguese.

I described the rules and tried them out in a browser. I used AI (Codex) to write the SilverScript contract, the demo and this README. That's my way of learning through *vibe coding*.

> **Experimental prototype. Please don't use real KAS.** The demo uses simulated funds. The contract compiles with sample keys, but its rules haven't been tested with transactions or independently audited.

## How I'd like it to work

- **Everyday payments.** I'd give my phone's hot key a 100 KAS budget, including fees.
- **Larger payments.** If a payment would take me over the remaining budget, I'd also sign it with my offline master key.
- **Lost phone.** I'd use the master key to replace the hot key without resetting what I've already spent.
- **Emergency.** I'd use the master key to move the entire balance, minus the fee, immediately to one address I chose when setting up the vault.

The master key can replace the phone key on its own. That makes it the most important key to protect.

## Try it with simulated KAS

Download [the demo](interface/dist/index.html) using **Download raw file** on GitHub, then open the HTML file in a browser. It runs locally, without a wallet. It simulates the rules in JavaScript and doesn't run the contract.

1. Send **80 KAS**. With the simulated 0.01 KAS fee, you have **19.99 KAS** left in the phone's budget.
2. Try sending **30 KAS**. The demo blocks the payment.
3. Check **Simulate offline approval** and try again. Both keys now approve the payment.

## What I'd love feedback on

The demo lets the phone use a fresh budget after **24 hours without vault activity**. A payment or a key replacement restarts the wait. There's no midnight reset.

- If you use KAS every day, when would you expect the budget to refill?
- If you know SilverScript, does [the contract](cofre.sil) match the behavior above? What would you test first?

<details>
<summary>SilverScript notes and compile command</summary>

The prototype tracks one vault UTXO. Each partial payment creates a single successor with updated state. The budget applies to that UTXO, not to an entire wallet.

| Entry point | Required keys | What happens |
| --- | --- | --- |
| `spend` | Hot | Counts the payment and fee against the budget. Can reset usage when the vault output is old enough. Must return change to the vault. |
| `approve` | Hot + master | Allows spending beyond the budget. If change remains, recorded usage is capped at the limit. |
| `rotateHot` | Master | Replaces the hot key and carries forward recorded usage. |
| `emergency` | Master | Sends the balance minus the fee to the preset P2PK destination. |

The [sample arguments](examples/args-teste.json) use known test keys, a 100 KAS budget, a wait of 864,000 DAA units and a maximum fee of 0.001 KAS. The demo uses a separate fictional fee of 0.01 KAS.

From the repository root with [silverc v1.0.2](https://github.com/kaspanet/silverscript/releases/tag/v1.0.2), run

```sh
silverc cofre.sil --constructor-args examples/args-teste.json -o cofre-teste.json
```

Transaction tests still need to check that the contract rejects overspending with the hot key alone, signatures from a replaced key and emergency transfers to a different destination. There is no KasSigner or M5Stack integration.

</details>
