# Models and effects

*Cosmetic only, no effect on results. Harness-tested only: none of the model or spell-effect IDs has been confirmed on the WoW: Forever client yet.*

## Win models

Big wins and bonuses bring out 3D models from the game client: your own character and the machine's NPC or creature. Your character shouts and points at a bonus trigger, and applauds then bows at a bonus total.

## The host NPC

Each machine's NPC stands beside the cabinet (right side) the whole time you play:

- welcomes you with its hello line,
- plays its feature move when a bonus triggers,
- reacts to big wins and bonus totals,
- laughs at some lost table hands and claps some won ones,
- waves goodbye.

NPCs have their own animation lists for each moment; a model without one just stands. Many NPCs have a second display ID as a fallback. Gadgetzan Deathroll's host is Marin Noggenfogger.

## Effects and look

- Every machine has its own bonus effect and its own 5-step big-win ladder by theme, from classic-era spell effects. A missing effect falls back to a shared one.
- A burst in each game's colours on bonus overlays and big-win banners; glint and dust ambients on Roulette, Blackjack and Dice; fallback backdrops where art may be missing.
- At least three voice lines per group (hello, feature, big win, bye) for every game; a sound file the client lacks is skipped.

## Settings and commands

| | |
|---|---|
| Settings > models checkbox | turns win models (and the host) off |
| Settings > **PREVIEW WIN EFFECTS** or `/bilgewater models preview` | plays the effects without a spin |
| `/bilgewater models` | loads every display ID and effect in a hidden frame and prints what this client lacks |
| `/bilgewater models host off` / `on` | hides or shows the host beside the machine |
| `/bilgewater voices off` / `on` | voice lines |

If you run `/bilgewater models` in game, please report what it says is missing (`/bilgewater bug ...`): that's how the IDs get confirmed for Forever.
