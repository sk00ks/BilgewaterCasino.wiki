# Installing

1. Go to the [latest release](https://github.com/sk00ks/BilgewaterCasino/releases/latest) and download **`BilgewaterCasino-<version>.zip`** (not the "Source code" zips).
2. Unzip it. Copy the **`BilgewaterCasino`** folder into `World of Warcraft\_forever_\Interface\AddOns\`, so you end up with `...\Interface\AddOns\BilgewaterCasino\BilgewaterCasino.toc`.
3. **Had an older test build?** Delete the old `GallywixEmporium` (or `GallywixKettles`) folder from `AddOns`. If it's still there, Bilgewater Casino switches it off at login and asks you to delete it.
4. **Fully restart WoW** (quit and relaunch, not just `/reload`). Art, sounds and new files only load at startup.
5. On the character screen, open **AddOns** and make sure **Bilgewater Casino** is ticked. If it says "out of date", tick **Load out of date AddOns**.

## Everyone at a table needs the same version

Type `/bilgewater version` and compare with the host's. A house turns away a "different build".

- v0.20.0 renamed the addon's network messages, so **a v0.19 client (Gallywix's Emporium) can't sit at a v0.20 house**, or the other way round.
- Adding or changing a game changes the build fingerprint, so the whole table updates together.

## Upgrading from Gallywix's Emporium

There is **no saved-data migration**. v0.20.0 starts with a fresh `BilgewaterCasinoDB`: old ledgers, balances, signing keys and settings stay behind in the old saved-variables file. Only test installs existed, so this was a deliberate fresh start. Settings go back to their defaults too (for example dice **ROLL: BY HAND** is back to AUTO), so if something "didn't carry over", check the setting first.

If your community is still called "Gallywix Net ...", rename it to start with **Bilgewater** (for example "Bilgewater Net 1"): only communities whose names start with "Bilgewater" are read now.
