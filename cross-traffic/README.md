# NPC Traffic Reactions

A driver already halfway through a green light may expect you to stop at your red. A driver who started changing lanes before you came up behind them may keep moving over. Give the same driver more warning and they have more time to react.

**Story mode, free roam** · Build 1.0.2.1 · PengVIn 0.3.3 with ABI 1.10 · Linux x86-64

## Install and try it

These steps apply once the Linux package is available. The current candidate has completed its planned tests and is awaiting release.

1. Close the game and launcher. Extract the Linux archive into your PengVIn mods directory. The default is `~/.local/share/PengVIn/mods/`. If you changed the directory in PengVIn, use that location.
2. Check that `cross-traffic/mod.toml` and `cross-traffic/libcross_traffic.so` are side by side. Enable **NPC Traffic Reactions** in **PengVIn Launcher → Mods**. The package starts disabled.
3. Launch story mode and enter free roam. Open **Pause → PengVIn → Mods → NPC Traffic Reactions**. Start with **Response → Natural**. Preferences persist across launches.

Drive on a multi-lane highway. Follow a car in its lane at about the same speed, roughly 20–30 metres back. Give a short honk or flash your high beams on and off. Try a different car for the next signal. A driver can ignore you, move right, pick up speed or tap the brakes. There is no command to pull over onto the shoulder.

For a comparison, switch to **Observe** and approach fresh traffic. This mode reports opportunities without starting interventions. To keep only the original street, pedestrian and fast-pass reactions, switch off **Highway pace**, **Passing behavior**, **Horn reactions**, **High-beam reactions** and **Driver mistakes**.

## Encounters

| Setting | Default | What it changes |
|---|---|---|
| Enabled | On | Pause all adjustments and timing logs without losing your choices. This is separate from the launcher's switch. |
| Response | Natural | Natural can change driving behavior. Observe lets you compare it with ordinary traffic. |
| Reaction delay | 1,000 ms | Adjusts the response window for crossings and running into traffic. Higher values allow later braking. The range is 650–1,200 ms in 50 ms steps. On the tested slider, position 351 of 551 is 1,000 ms. |
| Moving cross traffic | On | A driver already crossing your path can keep going when you approach unexpectedly. There is no minimum player approach speed. |
| NPC versus NPC | On | Applies crossing decisions to two nearby civilian cars. |
| Fast passes | On | When you close rapidly from behind, a merging driver may take longer to reverse a lane change already in progress. |
| Turns from a stop | On | A waiting or creeping driver can take a gap while expecting approaching traffic to stop. |
| Turn gap | Usual | Select Bolder for smaller gaps or Cautious for larger ones. Requires Turns from a stop. |
| Running into traffic | On | When you run into a moving car's path, the driver's braking or swerve can come late. |

## Highway drivers

These settings apply to suitable roads with multiple lanes in the same direction, generally rated 55 mph or higher. You don't have to be going 55 mph yourself. Drivers need room and a usable route. GTA can change their plans or brake independently.

| Setting | Default | What it changes |
|---|---|---|
| Highway pace | On | Gives drivers different preferred speeds. Traffic, corners and braking still limit actual speed. |
| Passing behavior | On | Lets a driver catching slower traffic try the adjacent left lane. This starts a pass. Fast passes affects an existing merge. |
| Vehicle influence | On | A sports car is more likely to draw a quicker driver. A minivan can still be the faster car. This switch alone triggers no actions. |
| Horn reactions | On | A fresh horn press can prompt one response from the car directly ahead. Holding the horn does not produce repeated rolls. |
| High-beam reactions | On | Flash for 50–710 ms behind the same car. Leaving the high beams on does not count. |

## Driver mistakes

**Driver mistakes** starts at **Usual**. **Rare** gives fewer drivers each tendency. **Off** disables the group and keeps the six choices below. All six start on. You can disable just **Close following** and keep the rest.

| Setting | What you might see |
|---|---|
| Lane drift | A distracted driver wanders toward an open neighboring lane and corrects. The original lane stays selected. |
| Inconsistent signals | A driver passing or giving way may signal at the start, signal late or omit the signal. GTA still operates its own indicators. |
| Close following | Some drivers briefly narrow an existing gap at similar speeds. A driver behind you gets no extra throttle from this setting if you are faster. |
| Speed lapses | A driver eases off the accelerator briefly and then resumes ordinary driving. Works with Highway pace off. |
| Hesitation | A driver starts to move left to pass, then settles back into the original lane. |
| Tight merges | Some drivers accept a smaller clear opening on the left. Requires Passing behavior. Projected overlap, rapidly closing traffic and disappearing lanes still block the move. |

**Close following cannot chase a faster lead car.** Both cars must be below 75 mph and below the posted limit plus 5 mph. On a 55 mph road the cutoff is 60 mph. The added throttle ends on braking, a widening gap, a small speed gain or after at most 3.4 seconds. GTA and Highway pace can still accelerate a car independently.

## Limits, compatibility and support

- The mod skips missions, activities, wanted situations and cutscenes. It targets eligible civilian cars. It does not calculate sight lines through every obstacle. Expect occasional close calls and collisions. A driver can still stop or abandon a move.
- No other traffic mod, helper, external program, network access or extra key binding is required. The Linux library uses the system C++ runtime. The mod checks the game build and route layout. Highway features can be unavailable if the layout changes.
- Avoid overlapping AI, route, speed and vehicle input controllers. Test without **Kronos True Traffic**, **Traffic Tune** or other traffic overhauls first. Other horn or high-beam mods can respond to the same controls.
- There are no direct save or game archive edits. Ordinary consequences such as vehicle damage can persist if the game saves. A lane change already accepted by the game can finish after you turn a switch off.
- **Show results** starts off. Turn it on for encounter messages in Natural. Observe reports opportunities. **Traffic and performance log** starts on. It writes local summaries to `.pengvin/logs/cross-traffic.log` under your mods directory. Disable it to stop the summaries. A request in the log does not prove the driver completed a move.

For an update, close the game and launcher, move the previous `cross-traffic` folder outside the mods directory and extract the new one. Keep the separate `.pengvin` folder for preferences. To undo an update, restore the previous folder. To remove the mod, disable it in the launcher, close the launcher and game, then remove only `cross-traffic`.

If the menu is missing, check for an extra nested folder, confirm the launcher switch and check your ABI. For help, [open an issue](https://github.com/KevinMilesCode/GTA6-NPC-Traffic-Reactions/issues) with the versions, road, speed, settings, other traffic mods and steps to reproduce. Share only a relevant log excerpt with personal details removed.

[Personal-use terms](LICENSE) · [Credits and notices](CREDITS.md)
