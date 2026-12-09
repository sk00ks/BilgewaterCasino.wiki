# Running a house

`/bilgewater house open` (and `/bilgewater house close`). Players' deposits are kept separate from your bankroll, and max bets are sized so you can always pay every seat's top win.

## My House

- Each player's **BALANCE** and **CASH-OUT ASKED** are shown apart, with TRADE, BOOKS and STAND UP buttons.
- **PAY NEXT** opens a trade with the player whose cash-out has waited longest. Their addon still has to accept before the gold goes in.
- Your addon signs a receipt for every cash-out request it hears, including ones that reach you over Bilgewater Net while the player is offline (see [[Cash-Outs and the Debt Board]]).
- **CLEAR SETTLED** clears finished accounts, but keeps any account in dispute or with a spin a late reveal can still win.
- A seat is only given with your yes: an account with no gold on your books can't take a seat back by spinning.

## Fixing a mistake

A trade you or the addon got wrong is fixed with a correction the player must accept: `/bilgewater house paid <name> <copper> [reason]` or `/bilgewater house received <name> <copper> [reason]`, or the Credit and Debit buttons in the BOOKS window. See [[Disputes and Corrections]].

## Stats

`/bilgewater stats house` shows your house's totals: spins hosted, gold cashed in and out, house net, by game and by player.

## Rehearse a busy house

Settings > **Rehearse a busy house** runs 4 to 40 bot seats against a pretend house inside your own client, to watch max bets and checks under load. Nothing is sent and no gold moves.

## Gadgetzan Deathroll tables

For the player-vs-player game your house only holds the pot and referees. You may take a rake of 0 to 3% (default 0): `/bilgewater pit rake <0-3>`. Players see it before they sit. See [[Gadgetzan Deathroll]].

## What the addon can't do for you

It can't force anyone to pay, including you. Players are told to play only at houses they trust, and unpaid cash-outs show on the debt board across Bilgewater Net.
