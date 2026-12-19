# The Brass Ladle

![Six empty seats of honour facing a torchlit arena and the announcer’s balcony](./Brass-Ladle-Landing.webp)

The party has the front row. Once the last plate is cleared, they’re the show.

## Install in Foundry VTT

In **Add-on Modules → Install Module**, paste this address into **Manifest URL** and choose **Install**.

```text
https://github.com/edakanari/brass-ladle-releases/releases/latest/download/module.json
```

Version 1.3.4 targets Foundry VTT 14.371 and D&D 5e 6.1.2. Existing worlds on Foundry 14.370 and D&D 5e 6.1.0 or later remain supported on v14. In the world, open **Game Settings → Manage Modules**, tick **The Brass Ladle · Extended** and save. After the reload, click **Brass Ladle** near the top left to open the controls.

Everyone gets the button when they join. Closing the HUD brings the button back. The ladle icon folds the bottom bar down to the same label. **Alt + Shift + L** and `/ladle` are optional shortcuts.

## At the table

Follow the gold button to register, sign or take the next action. **Menu** holds the rest of the controls. For the full desk choose **Menu → Full board**, then **Back to HUD** to return.

- GMs can open **Set terms** after the first registration. Expand **Encounter settings** for optional rules. **Criticals** covers all six critical hits and fumbles. Choose **Menu → Settle bout** to award the party.
- Players can **Cheer** from the front row, use **My bout** in the pit and **Score** when a stumble is open. Choose **Menu → Crowd & votes** to nominate a star.

## GM controls

**Menu → Setup** stays beside **Full board**. Link scenes, check monsters, rehearse the world or open the restaurant here. **More tools** holds the seating plan, announcements and reference books.

**Full board** shows one task at a time. Choose a section on the left, or use the **Section** list in compact view. Registration starts on **Champions**. Choose **Set terms** when the roster is ready.

- **This round** shows the encounter, fighters and critical rolls. **Judge action** replaces **Next round** while a cheer awaits a ruling.
- **Opponents & scene** holds scene activation, opponent preparation, fighters and tactics. **Front row** holds the crowd vote controls and Favour adjustments.
- **Settle bout** opens the result choices. Enter the award and confirm before sharing it with players. **Ledger** keeps the activity log and bout history.
- **Announcements** holds Tobin’s lines, the seating plan and sound cues. **Back to HUD** returns you to the bottom bar.

## Give the party a front row

Create a gridless scene with token vision off. Choose the included image for the background.

```text
modules/brass-ladle/assets/Brass-Ladle-Landing.webp
```

You can also [download the landing artwork](./Brass-Ladle-Landing.webp) separately. Link your own restaurant and arena scenes in **Menu → Setup → Link scenes** at any time. No battle maps, actor data or compendiums are included.

## Playtest notes

- All players sign before the arena is revealed. Sending one fighter still draws opponents for the full registered party.
- The GM enters each award and chooses **Confirm & reveal**. The draft stays on the GM’s device. Keep secrets out of shared world settings.
- If every entrant has been extracted during a finale, choose **Defeat**. The GM can still select a win in this version.
- Review the provisional level 13 budget before using it. Show the house offer before the final vote. During combat, GMs can check **Menu → More tools → House & sponsors** for new requests. Players use **Menu → House & sponsors**.
- Test round and critical listeners in your own world before using them in a live game. Resolve changes to HP and character sheets manually.

[Release downloads](https://github.com/edakanari/brass-ladle-releases/releases) · [Module manifest](./module.json)
