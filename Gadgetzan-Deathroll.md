# Gadgetzan Deathroll (player vs player)

*Harness-tested only: not yet seen in game.*

2 to 8 players at one house's table roll down in turn from 100, 1,000 or 10,000.

- **Last Man Standing:** a 1 knocks you out and the range resets; the last one left takes the pot (heads-up pays 2x).
- **Sudden Death:** the first 1 loses their stake and the others split the pot.
- **Rail bets:** players not in a Last Man round can BACK a seat.

## The house

The house risks none of its gold: it holds the pot, referees, and may take a rake of 0 to 3% (default 0, `/bilgewater pit rake <0-3>`). The rake is shown before anyone sits and signed into the round. The host NPC at this table is Marin Noggenfogger.

## Fairness

- Every seat commits to a secret before the round locks; the house signs the lock (terms, every commitment, every rail bet); secrets go out only once all are in, and every client plays the round itself.
- Rolls come from all the secrets together, so nobody can pick a number. **No roll is ever read from chat**: a "rolls 37 (1-100)" line in /say or a whisper is just typing.
- A seat that never reveals is out first.
- Stakes, rail bets and winnings are signed ledger entries like every other; each player's client checks them against its own result and freezes the pair on a wrong or missing one.

## Known limit

With 3 or more seats, a dishonest house plus two colluding seats could drop one of them to redraw a losing round, at the cost of that seat's stake. Heads-up is immune.

You can't play Deathroll against the house: it's player vs player only. (The solo Hi-Lo/Deathroll dice game against the house is Grim Guzzler Dice; see [[Games]].)
