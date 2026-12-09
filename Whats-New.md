# What's new

The full dated history is in [ROADMAP.md](https://github.com/sk00ks/BilgewaterCasino/blob/main/ROADMAP.md).

## Upcoming (open pull requests)

- Trade flags read **"(flagged by N)"**, counting distinct reporters.
- luacheck in the development checks.
- More polish and trade-flag signature work is in progress on main.

## On main since v0.20.0 (harness only, no protocol or fingerprint change)

- **Cash-out receipts:** the host's addon signs a receipt; you're told whether the host got your request, warned if they look offline, and the request is relayed over Bilgewater Net. The debt board has a **HOST GOT IT?** column.
- **Dispute resolver hardening:** automatic corrections need the entry in your own book too; bad times from the other side can't break the window; trade flags only from table partners.
- **House seats:** no seat without the host's yes; an old build's mail note opens no account; CLEAR SETTLED keeps money records.
- **Correction popups** only from your own hosts.
- **Plain about what's public:** Link my characters says it posts every character on the account; the /say beacon is gone.
- **One polish standard for every game:** the host NPC beside every machine, each machine's own bonus effect and big-win ladder, fuller voice groups, `/bilgewater models` self-check.

## v0.20.0: the addon is Bilgewater Casino

- Renamed from Gallywix's Emporium. Folder, .toc and zip `BilgewaterCasino`; commands `/bilgewater` and `/casino`; Gallywix Net is **Bilgewater Net**; saved data `BilgewaterCasinoDB` (no migration).
- Network message prefixes renamed: **the whole table needs v0.20.0**.
- An old `GallywixEmporium` folder is switched off at login.

## v0.19.0

- Balances stay in sync and money moves only by agreed trade; mail off for table gold.
- Separate balance and cash-out request; freeze on disagreement; corrections both sides accept; the dispute resolver; trade helper (PAY NEXT, REFILL) and trade watch.
- **Gadgetzan Deathroll**, player vs player.
- Signing-key rotation and revoke; inbound message gate; strict wire numbers.
- Win models, busy-house rehearsal, house stats, icons and backdrops.
