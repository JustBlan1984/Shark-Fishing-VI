# Shark Fishing VI

Hook, fight and land sharks from your boat in GTA VI on PC. By **CriminalGamer84**.

Sharks swim in the game's sea, but its own fishing isn't built around them. This mod turns the game's sharks into a real catch, with the game's own rod, line and reel.

![A great hammerhead alongside the boat](images/hammerhead-landed.webp)

- **Five sharks:** hammerhead, tiger, bull, blacktip and nurse
- **A real fight:** the shark makes several runs and takes line; it rests, you reel. It ends when you reel it in, cut the line or break it
- **Sonar on your boat:** water depth in feet, fish and shark fins within 300 ft, with a ping for each new shark
- **Landing scene:** the shark is led along the side of the boat and waits there until you throw it back
- **Catch card:** its weight in pounds and ounces, and your heaviest of each kind
- **Night glow** on the lure

> **Beta 2.** Offline story mode only. This is an unofficial fan mod and isn't connected to or endorsed by Rockstar Games or Take-Two Interactive. It contains no game files. Back up your saves first.

## What you need

- GTA VI build **1.0.2.1**
- **VISE 0.9.5 or newer**. VIctory Suspect 2.2.0 and newer already include it. With another launcher, get [VISE](https://github.com/letilav0/VISE/releases).

If you use another fishing mod, turn it off first. They haven't been tested together.

## Install

1. Download **Shark-Fishing-VI-beta-2.zip** from [Releases](https://github.com/JustBlan1984/Shark-Fishing-VI/releases). Don't use GitHub's green **Code > Download ZIP** button: that is the source, and its folders don't fit.
2. Close the game.
3. Open your engine folder, the one that has VISE's `plugins` and `scripts` folders in it. In VIctory Suspect, use **Open engine folder** in the launcher.
4. Copy the zip's `plugins` and `scripts` folders into it and let Windows merge them. None of VISE's files get replaced. Always copy both folders: the plugin and the scripts belong together.
5. Start the game and load story mode.

It won't show up on Suspect's Mods page, which only lists Suspect's own mods. To check that it loaded, open `vise.log` in the engine folder and look for `[Shark Fishing] beta 2 loaded` and `drop block ready`.

When Suspect updates, it makes a new engine folder. Copy the mod into that one too, and also the file `scripts\.data\shark_fishing.json` from the old one: it holds your records and settings.

**Coming from beta 1?** Copy the new files over the old ones, then delete `shark_fishing_range1.png`, `shark_fishing_range2.png` and `shark_fishing_range3.png` from `scripts\lib` if they are there. The sonar key is now Delete.

## How to play

1. Take a boat out to sea, take out the fishing rod and pick the **large saltwater lure**.
2. Watch the sonar on the left. You're the arrow in the middle, dots are fish, and a white fin is a shark. The rings are 50, 150 and 300 ft away.

   <img src="images/sonar.png" alt="The sonar, with a shark ahead and 111 ft of water" width="300">

3. Cast near a shark and hook any fish. Don't rush it in: keep it out there and the shark may come and take it. Then the real fight starts.
4. Reel while the shark rests. Ease off while it runs, or the line breaks. The left stick directs the shark: pull it down during a run to raise the rod, which slows the shark while it still takes some line, and push it to a side to turn it. Down and to a side does both.
5. Bring it to the boat and look it over. It waits there until you throw it back; you can sit down at the helm meanwhile. Walk more than 49 ft away and it is gone. If you read "Find a clear spot" or "No room to land the shark", move to a spot with more room, or on a flat beach closer to the water. "Stand still" means the boat was shaken too much: stay in one place for a few seconds and the landing begins.

| | Controller | Keyboard and mouse |
|---|---|---|
| Reel | Rotate the right stick | Left mouse button |
| Turn the shark to a side | Left stick left / right | A / D |
| Raise the rod, slows a run | Left stick down | S |
| Cut the line | B / Circle | R |
| Throw back | B / Circle | R |
| Sonar on or off, in a boat | RB + left stick click / R1 + L3 | Delete |
| Lure glow on or off, with the rod out | | Shift + Delete |

The sonar only shows while you're in a boat, and it goes away during a shark fight. The lure glows from 6 pm to 7 am.

If the game ends its own catch while the shark is still fighting, the fight goes on. To end it yourself, hold Throw back for a little over half a second (0.6 s). To throw back a shark that is waiting at the boat, a short press is enough.

## Known rough edges

- This is an early beta. Some of beta 2's changes have only been tested outside the game so far, so expect a few surprises.
- The tiger and the hammerhead have had the most testing.
- The hook can sit a little off from the shark's mouth.
- The shark's body can look stiff for moments.
- A big shark can clip the hull if your line runs almost along the boat.
- Sharks can only be thrown back, not kept.
- A shark near your fish doesn't always take it. That's the game's own decision.
- The mod can't see when the menu of Suspect or Kerosene is open. B or R pressed there also throws back a shark that is waiting at the boat, and Delete switches the sonar.
- On a very broken coast the sonar leaves out the finest strips of its depth colors.
- After you change or add files of the mod while the game runs, restart the game if a picture is missing.

## Report a problem

[Open an issue](https://github.com/JustBlan1984/Shark-Fishing-VI/issues) and tell me which shark it was, which boat, whether you used a controller or keyboard, and what looked wrong. A clip helps.

If the mod stopped working, add `vise.log`. Copy it before you start the game again, because it gets overwritten. It can contain your Windows user name, so look through it first.

## Uninstall

Close the game, then delete from the engine folder:

- `plugins\shark-fishing.asi`
- `scripts\shark_fishing.luau`
- the folder `scripts\shark_fishing`
- every file in `scripts\lib` whose name starts with `shark_fishing_`
- `scripts\.data\shark_fishing.json`, unless you want to keep your records and settings

## License

Copyright (c) 2026 CriminalGamer84. **All rights reserved.** You're welcome to download the mod and play with it. Please don't re-upload it, put it in a mod pack or launcher, or publish changed versions without my permission. Link to this page instead. Videos and streams are fine. The full terms are in `LICENSE.txt`.

## Credits

Made by CriminalGamer84, with AI assistance from Claude (Anthropic). Runs on [VISE](https://github.com/letilav0/VISE) by letilav0 (MIT, see `VISE-LICENSE.txt`).
