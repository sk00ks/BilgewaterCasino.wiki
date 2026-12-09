# Safety and fairness

`/bilgewater safe` (or **Is it safe?** in the menu) spells out what the addon can and can't do with your gold.

## Provably fair

Before you spin, the house commits to its seed and you commit to yours. Results come from both, so neither side can choose the outcome, and your client checks every result.

- **History > SPIN CHECKER** re-runs any spin on your own PC and shows every check; **REPLAY** plays it again with the proof, your bet and your balance beside the machine.
- `/bilgewater verify [n]` checks a spin in chat.

## Your gold

- **Gold only moves when someone clicks Trade**, and only trades both addons agreed to count. Mail, a hand trade and promises in chat don't.
- Every balance is a hash-chained ledger signed by both sides with Ed25519 keys. If the books disagree, the account freezes until both accept a fix ([[Disputes and Corrections]]).
- **What no addon can do: force anyone to pay out.** Play only at houses you trust, keep deposits small with new ones, and use the [[debt board|Cash-Outs and the Debt Board]].

## Fake rolls mean nothing

A real `/roll` is a yellow system message. A "rolls 37 (1-100)" line in /say, a whisper or coloured text is just typing. The addon never takes rolls from chat.

## Your signing key

- **Never share your `WTF` folder** (or its SavedVariables). It holds your character's signing key: whoever has it can sign as you. Run only addons you trust alongside this one.
- If you shared it or think your key leaked: `/bilgewater rotate-key revoke`, then `/reload`. Your old key hands over to a new one; balances, debts and cash-outs stay. `/bilgewater rotate-key` swaps keys without the hurry, once a day.
- **"Signing key contested"** beside someone means two different key changes came from their old key: gold with them freezes until they show you their key themselves. **"New key, unverified"** means their key changed with no handover: be careful.

## Message checks

Numbers off the wire are parsed strictly, messages are size-capped, unknown senders are gated, and popups (seat offers, corrections, trade flags) only come from players you actually have a table or debt with.

## Blizzard's rules

Moving gold for games of chance is at your own risk under Blizzard's rules. Keep it among friends; the addon never advertises.
