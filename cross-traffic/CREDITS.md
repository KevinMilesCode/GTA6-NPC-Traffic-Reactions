# Credits and licenses

**NPC Traffic Reactions** by [KevinMilesCode](https://github.com/KevinMilesCode). The [personal-use terms](LICENSE) apply to the original work. The permissions below continue to apply to third-party material.

## Code and data

| Contributor | Use | Notice |
|---|---|---|
| PengVIn contributors | C header for the PengVIn mod API, ABI 1.10 | MIT. The full header includes the notice in `src/pengvin_mod.h` in source builds and `PengVIn-SDK-NOTICE.txt` in the prebuilt package. |
| [KronosQC](https://github.com/KronosQC21/Kronos-True-Traffic/tree/5362a570db547a2e644d40d7018a71974dd0e308/src) | Highway route lookup, lane numbering, speed bookkeeping and interpolation adapted from Kronos True Traffic. The mod adds its own reactions, checks and timing. | [MIT](KRONOS-LICENSE.txt) |
| [dydrmr](https://github.com/dydrmr/WaitYourTurn) | Wait Your Turn informed the junction entrance lookup. The lookup matches the two approaches to a projected crossing. | [MIT](WAIT-YOUR-TURN-LICENSE.txt) |
| [ACDevkit and the Kerosene contributors](https://github.com/ACDevkit/Kerosene) | Vehicle names and model-key algorithm used to generate the model table. Also a reference for arrays, vectors, probes and game state. | [MIT](KEROSENE-LICENSE.txt) |
| [ScriptHook VI NativeDB](https://github.com/modpapi/scripthook-vi) via [ViceHook](https://github.com/0x000NULL/vicehook) | A subset of identifiers and argument layouts adapted to local names and PengVIn argument packing. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## References

[VISE](https://github.com/letilav0/VISE) and [Driving Overhaul](https://github.com/atef1995/gta6-driving-overhaul) helped identify vehicle controls and driver state. The mod runs independently of these projects.

[Side-road intrusions](https://driverresearchinstitute.com/resource/driver-response-times-to-side-road-path-intrusions-from-shrp-2-naturalistic-database/), [rear-view gap selection](https://experimental.psychologie.uni-mainz.de/files/2025/01/2022bernhard-privilege.pdf) and the [Human Factors Guidelines for Road Systems](https://www.nationalacademies.org/read/29158/chapter/14) informed the distinction between seeing traffic and recognizing a threat. Reaction times, driver tendencies and gap thresholds here are gameplay choices.
