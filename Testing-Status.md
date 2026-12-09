# Testing status

Bilgewater Casino is tested in two ways:

- **Harness:** the addon's Lua runs on node through Fengari, with a fake WoW API, in 60+ test suites plus a simulator per game. This checks rules, payouts, ledgers, signatures and messages, but not the real client.
- **In game:** actually played on WoW: Forever.

Most features since v0.14 are **harness-tested only**. Please report anything odd with `/bilgewater bug`.

## Seen in game

| Feature | Notes |
|---|---|
| Login, signing key creation, signed open-house record | checked after a full restart (Dec 3) |
| Ed25519 signatures | signatures made in game matched OpenSSL byte for byte |
| Practice table spins | play and verify; nothing on the practice table is signed |
| Settings page layout | rows fit |
| Two-player seating on Forever's "First Surname" names | first real two-player test found the realm-less name bug; seating worked after the v0.18.2 fix |
| Being stood up by the host | found in game, fixed in v0.18.3 |

## Harness only (not yet seen in game)

| Feature | Since |
|---|---|
| The Bilgewater Casino rename (names, commands, network prefixes, community names) | v0.20.0 |
| Balances in sync, money only by agreed trade, mail off for table gold | v0.18.7 to v0.19.0 |
| Freeze on disagreement, dispute resolver, corrections | v0.19.0, hardened after v0.20.0 |
| Trade helper, trade watch and flags | v0.19.0 |
| Debt board hardening, forged-claim protection | v0.19.0 to v0.20.0 |
| Cash-out receipts, host-offline warning, "HOST GOT IT?" | after v0.20.0 |
| House seat fixes, CLEAR SETTLED keeps money records | after v0.20.0 |
| Correction popups only from your own hosts | after v0.20.0 |
| Gadgetzan Deathroll (player vs player) | v0.19.0 |
| Signing-key rotation and revoke, inbound message gate | v0.19.0 |
| Win models, host NPCs, per-game effects, `/bilgewater models` | v0.19.0, polish after v0.20.0 |
| Busy-house rehearsal, house stats | v0.19.0 |
| Spin checker / replay, Is it safe? page, max payout shown | v0.16.0 to v0.17.1 |
| Gurubashi Brawl and most v0.14+ machines | v0.17.0 |

## Upcoming (open pull requests)

- **Trade flags "(flagged by N)"**: counts distinct players who flagged someone, so one player can't inflate the count.
- **luacheck** for leaked globals in the development checks.

Other work on main is in progress (game polish, trade-flag signatures); this page will be updated as it lands.
