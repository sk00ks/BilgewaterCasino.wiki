# Development

## Repository layout

| Folder | What it is |
|---|---|
| `BilgewaterCasino/` | the addon (the folder that goes in `AddOns`) |
| `docs/` | the player guide (HTML and PDF) and agent docs |
| `tools/` | test harness (Lua via Fengari on node), simulators, build scripts |
| `website/` | a local-only stats and verification page |
| `ROADMAP.md` | design notes and dated change history |

## Running the tests

```
cd tools
npm install
node run.js test_<name>.lua
```

`run.js` exits 0 even on a Lua error, so check the output for `LUA ERROR` and the suite's PASSED line. Fengari uses 32-bit integers, so very large numbers overflow in the harness (the game's Lua uses doubles).

Other checks:
- `tools/check_syntax.lua`: every file in the .toc, Lua 5.1 syntax and limits.
- `node tools/audit_polish.js`: every game meets the polish standard (skin, icons, voices, effects, host NPC, big-win ladder, paytable, simulator, quick test).
- Simulators (`tools/sim_*.lua`) play millions of spins through the same engine code the addon runs and check each game's RTP.
- **Upcoming:** `luacheck BilgewaterCasino` with a `.luacheckrc` at the root that allows only the addon's own globals (open pull request).

## Rules for contributions

- Work happens on `agent/*` (or feature) branches and pull requests; merges to `main` need the owner's OK.
- Rules for agents and contributors are in `AGENTS.md` files (root first, then each folder's own).
- No personal data in the repo: no real names, real character names, e-mail addresses or local paths.
- Slots copy a real slot's rules and published stats only, with original Warcraft names and art. Only hidden math (weights, landing rates) is tuned; no invented visible mechanics.
- Adding or changing a game's math changes the build fingerprint, so a whole table must update together. Cosmetic changes don't.
- New `.lua` files need a full WoW restart to load, not just `/reload`.
