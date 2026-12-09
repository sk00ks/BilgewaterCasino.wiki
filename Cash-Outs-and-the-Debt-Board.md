# Cash-outs and the debt board

## Cashing out

Cashing out is always your own click. Nothing is asked for on your behalf.

- **CASH OUT BY TRADE** on My Table,
- **ASK FOR PAYOUT** beside the host on the debt board ("Your gold with hosts"), or
- `/bilgewater cashout HostName [copper]`.

It works when you're not seated and when the host is offline: the request goes out as soon as both of you are online. `/bilgewater cashout cancel HostName` takes it back.

**Settings > "Cash-out point"** only stops autospin when your balance reaches it and reminds you to cash out. It doesn't ask the host for anything.

## Signed receipts: did the host get it?

*New after v0.20.0 (on main, harness only; not seen in game yet).*

- **Received:** when the host's addon hears your request it signs a receipt, and you're told once, in green, that the host received your cash-out request.
- **Not received:** if your whisper to the host bounces, or no receipt comes back within about 8 seconds, you get a warning: the host looks offline, how many Bilgewater Net members are online, and that the request is kept and goes to the host as soon as their addon is heard from. It's only a warning; nothing is blocked. If the receipt arrives later, you're told then.
- **Relayed over the net:** your request also travels inside your signed debt claim on Bilgewater Net. A host whose addon missed the whisper picks it up from the claim and answers with a signed receipt, by whisper and as a net record. So you and the host never need to be online at the same time.

## The debt board

Menu > debt board, or `/bilgewater debts`.

- Your request goes on the board at once, with how long it has been unpaid. The page shows "seen by N Bilgewater Net members" and whether the host's addon has confirmed it. N is a guide: one person can play several characters.
- **HOST GOT IT?** column, per claim:
  - **yes, signed**: the host's own key signed a receipt for exactly that request and amount;
  - **not yet**;
  - **signed, unchecked**: the claim's key isn't confirmed as the host's. A made-up claim can carry its own key and its own receipt, so it never shows "yes".
- Your own rows say "the host received it (signed receipt)" or "host offline, not received yet (N net members online; relayed when possible)".
- Claims only count under the character's own first-hand key: a forged claim under a key someone else passed on can't outrank or hide a real debt.

## Hosts: paying out

See [[Running a House]]: **PAY NEXT** opens a trade with the player whose cash-out has waited longest.
