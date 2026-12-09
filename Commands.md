# Commands

`/casino` works the same as `/bilgewater`. (`/gallywix`, `/kettle` and `/kettles` were removed in v0.20.0.)

## Playing

| Command | What it does |
|---|---|
| `/bilgewater` | the machine |
| `/bilgewater menu` | games, tables, your house, history and settings |
| `/bilgewater practice [house gold]` | practice table with pretend gold |
| `/bilgewater play <name>` | sit at someone's house |
| `/bilgewater leave` | leave the seat (your balance stays there) |
| `/bilgewater safe` | the Is it safe? page |
| `/bilgewater verify [n]` | re-check a spin |
| `/bilgewater stats` | your totals |
| `/bilgewater log` | recent activity |
| `/bilgewater version` | your build (must match the host's) |

## Money

| Command | What it does |
|---|---|
| `/bilgewater cashout [host] [copper]` | ask for your gold back (seated or not, host online or not) |
| `/bilgewater cashout cancel <host>` | take a cash-out request back |
| `/bilgewater debts` | the debt board |
| `/bilgewater dispute <name>` | compare books with someone |
| `/bilgewater flags [name]` | mid-trade warnings |

## Hosting

| Command | What it does |
|---|---|
| `/bilgewater house open` / `close` | open or close your house |
| `/bilgewater house paid <name> <copper> [reason]` | offer a correction (you paid them) |
| `/bilgewater house received <name> <copper> [reason]` | offer a correction (they paid you) |
| `/bilgewater payout <name> [copper]` | pay a player out |
| `/bilgewater stats house` | house totals by game and player |
| `/bilgewater pit rake <0-3>` | Gadgetzan Deathroll rake, in percent |

## Bilgewater Net

| Command | What it does |
|---|---|
| `/bilgewater net` | the net page |
| `/bilgewater chat <text>` | talk on net chat |
| `/bilgewater netchat on` / `off` | net chat in your chat window |
| `/bilgewater mute <name>` | hide someone |
| `/bilgewater communities` | Bilgewater communities and join codes |
| `/bilgewater invite <code>` | give your community's join code to the net |
| `/bilgewater autoinvite off` | stop inviting players to your community |

## Keys

| Command | What it does |
|---|---|
| `/bilgewater rotate-key` | new signing key, handed over by the old one (once a day) |
| `/bilgewater rotate-key revoke` | your key may have leaked: replace it now |
| `/bilgewater rotate-key confirm` | resend your key |
| `/bilgewater rotate-key cancel` | cancel a pending rotation |

## Look and sound

| Command | What it does |
|---|---|
| `/bilgewater models` | list model and effect IDs this client lacks |
| `/bilgewater models preview` | preview win effects |
| `/bilgewater models host off` / `on` | the host NPC beside the machine |
| `/bilgewater voices on` / `off` | voice lines |

## Reporting a problem

`/bilgewater bug <what you saw>` opens a box with a report already selected (your build, the table, your last spins and any Lua errors from the addon). Ctrl+C and paste it to the host. Nothing is sent automatically.
