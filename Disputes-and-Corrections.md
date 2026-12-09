# Disputes and corrections

Every balance is a hash-chained ledger signed by both sides. If your book and the house's book ever disagree, the account **freezes on both sides**: no spins, deposits or payouts between you until it's sorted. My Table shows FROZEN and why.

## The dispute resolver

**BOOKS** on My Table, or `/bilgewater dispute <name>`, puts both books side by side.

Both addons first try to fix it themselves:
- a deposit or payout the house booked that neither addon agreed to is reversed;
- an agreed trade that never got booked is added.

An automatic fix that undoes an entry on the house's book is taken only if **your own book** has the same entry (same count and chain hash). If it's only in the copy the house sent, you get the usual Accept/Reject popup instead, so a house can't slip a made-up entry into its copy to move your balance.

## Corrections need both sides

Anything the resolver can't fix needs a correction, and **a correction counts only when both addons accept it**. The house offers it; your addon shows the amount, the reason and your new balance, and you click Accept or Reject. A rejected one stays disputed on both sides. Nobody can change your balance on their word alone.

Correction popups only come from hosts you actually deal with: your seat's host, a host holding your gold, or a host whose signed statement you keep on the debt board. Anyone else's is logged and ignored.

Hosts offer corrections with `/bilgewater house paid <name> <copper> [reason]`, `/bilgewater house received <name> <copper> [reason]`, or the Credit and Debit buttons in the BOOKS window.

## Trade warnings ("flags")

If the other player's addon goes silent or offline in the middle of a table trade, your addon writes a signed note of what it saw. It doesn't book or freeze anything; it's evidence for the books window and shows as a tag beside their name. `/bilgewater flags [name]` lists them.

- Only a table partner (or someone your own flags name) can send you a flag about a trade.
- **Upcoming (open pull request, not merged yet):** the tag will read **"(flagged by N)"**, counting distinct players who flagged someone, each once, instead of adding up the totals that net records claim. `/bilgewater flags <name>` will say "N players flagged them".

All of this is harness-tested only; none of it has been seen in game yet.
