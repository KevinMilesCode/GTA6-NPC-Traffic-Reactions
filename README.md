# NPC Traffic Reactions

**Story mode on PengVIn** · Linux x86-64 · Build 1.0.2.1 · PengVIn 0.3.3 with ABI 1.10

A car is halfway through a green light. You run the red. Does the other driver see you in time, or keep going because they expect you to stop?

NPC Traffic Reactions gives civilian drivers less time to undo a decision when you surprise them. Some keep going. Others still brake, swerve or back out of a merge. The mod leaves their routes and destinations in the game's hands.

**Version 1.2.1 has completed its planned tests.** The package and source are still private. The [player guide](cross-traffic/README.md) covers all 23 settings.

## What the road tests showed

In six matched rightward merges, five drivers in the unmodified game were pulling back at 0.8 seconds. With the mod on, all six were still merging. By 1.2 seconds, all five we could still measure were pulling back. A driver in a separate 35 mph crossing test still stopped. A delayed reaction can change the timing without causing a crash.

**Driver mistakes** are a separate choice. They change how a driver behaves before you surprise them, even on a quiet road. Tests in the game showed both ordinary signals and missed signals. Late signals and tighter passing gaps have only been confirmed in simulation. The tests did not isolate a consistent change in highway cruising speed.

## What changes on the road

| Encounter | What to watch for |
|---|---|
| Running a red light | A driver already crossing may continue. A waiting driver may pull out. Set reaction delay and turn gaps separately. A separate switch covers crossings between two other cars. |
| Cutting through traffic | A merging driver may keep coming over for a moment before reacting to a fast pass. |
| Running into the street | Drivers may brake or swerve later when you surprise them on foot. |
| Cruising on a highway | Some drivers cruise slowly. Others pass on the left. Sports cars draw quicker drivers more often, and a minivan can still pass one. |
| Asking someone to move | Honk or flash your high beams from behind. A driver might ignore you, change one lane to the right, speed up briefly or tap the brakes. The mod never asks drivers to pull off the road. |

### Six optional driver mistakes

A distracted driver can drift toward the lane marking or ease off the gas. A hesitant driver can start to pass and then change their mind. Other drivers signal late, skip the signal, follow a little closer or accept a smaller gap.

Each behavior has a switch. **Driver mistakes → Rare** reduces their frequency. **Off** disables all six while keeping the rest of the mod running. Close following cannot add throttle to chase a faster car.

### Compare it for yourself

Open **Pause → PengVIn → Mods → NPC Traffic Reactions**. Start with **Natural**, then try the next stretch in **Observe** to see what the mod would have considered. The **Enabled** switch pauses all adjustments. **Show results** and the local **Traffic and performance log** are independent.

The mod focuses on free roam and steps aside during missions, activities and wanted situations. It adds no hotkeys and needs no other mods. Avoid running another traffic controller at the same time. Ordinary game consequences, including damage from a collision, can persist.

[All 23 settings and installation](cross-traffic/README.md) · [Support](https://github.com/KevinMilesCode/GTA6-NPC-Traffic-Reactions/issues) · [Credits](cross-traffic/CREDITS.md)

By [KevinMilesCode](https://github.com/KevinMilesCode). [Personal use permitted](LICENSE). Third-party terms remain in effect.
