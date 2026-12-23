# The Brass Ladle

![The arena from the six seats of honour](./Brass-Ladle-Landing.webp)

The Guild has the front row. After dinner, they’re the show.

## Install or update

**The Brass Ladle · Roll Tables 1.5.0** targets Foundry VTT 14.371 and D&D 5e 6.1.2. Back up your world before upgrading. Use **Update** for an existing installation. For a new installation, paste this address into **Add-on Modules → Install Module → Manifest URL**.

```text
https://github.com/edakanari/brass-ladle-releases/releases/latest/download/module.json
```

In your world, enable **The Brass Ladle · Roll Tables** under **Manage Modules**. After reload, click **Brass Ladle** near the lower left or type `/ladle`. The separate 1.5.0 standalone world already has the controls built in. Leave this add-on disabled there.

## Run a bout

1. The GM chooses the arena, average party level and full party size. Choose **Mixed**, **Magic-heavy** or **Melee-heavy** for the party. The full party sets the budget, even when only one champion steps in.
2. Ask a player to **Roll encounter**. Their D100 appears in chat. The GM receives the roster, opening move and XP in a separate card. Use **Share intro** to reveal the story. For physical dice, open **Use a player’s number or browse**.
3. Roll a floor effect if you want one. Players can also roll a **Double-Up** or **Pick a challenge**. Choose **One fighter** for a solo bout.
4. The GM can activate a matching scene and **Prepare opponents**. Check the edition and confirm any imports or hidden placements. Use your own books or Actor packs for additional monsters.
5. In **Bar & gold**, post the six drink names, mark each glass served and reveal effects when ready. Track the pot per champion. **Lose pot** protects base pay. Review the payout before posting it.
6. **Other rolls** has critical hits, fumbles, sponsors, bribes and finales. Resolve effects on character sheets. Skip the manual roll if another module already handles it.

The new panel skips registration, signatures and crowd prompts. It leaves the previous board untouched. The tray and gold are saved in the GM’s browser. Start a new evening or note the old pot before switching.

## Optional hotbar macro

Create a **Script** macro with this command to open the same layout. Players get the player controls.

```js
globalThis.BrassLadle.open()
```

GMs can open the drinks directly with `globalThis.BrassLadle.open("bar")`.

## What’s included

The add-on supplies player and GM panels with 100 themed rolls per rank in each of 11 arenas. Creature line-ups can recur. Scene names should match the arena selector. **Original** also accepts **The Opulent Pit**, and **Eldrich** also accepts **Eldritch**. Maps, NPCs and native world tables are separate.

The published installer keeps the landing image at `modules/brass-ladle/assets/Brass-Ladle-Landing.webp` for existing scenes.

[Release downloads](https://github.com/edakanari/brass-ladle-releases/releases) · [Previous installer](https://github.com/edakanari/brass-ladle-releases/releases/tag/v1.4.0)
