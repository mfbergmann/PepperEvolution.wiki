# Test sessions on the robot

Details and numbers are in [docs/HANDOFF.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/HANDOFF.md) and the results sections of [docs/ROADMAP.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ROADMAP.md).

| Date | Where | What | Findings |
|------|-------|------|----------|
| 2026-09-11 | Virtual Pepper (NAOqi desktop build) | Every bridge endpoint against real NAOqi | Three bridge bugs fixed (sonar 0.0, missing awareness stimulus, awareness vs head moves) |
| 2026-09-22 | Office | First contact: all endpoints, events, camera, microphone, emergency stop, touch reactions, first voice | Five hardware-only bugs fixed; voice 7-12 s to first word, cut to 2.6-3.9 s |
| 2026-09-22 | Open public room | Base moves with odometry; model comparison (typed and spoken); speech-to-text recordings | M0 complete; Sonnet 5 medium chosen; recogniser the weak link in noise |
| 2026-09-22 | Offline | Speech-to-text comparison on the recordings | Nemotron streaming chosen (6 % vs 37 % word errors) |
| 2026-09-23 | Office | Nemotron live; people smoothing and "Around you" line | 5/5 spoken prompts heard exactly; people events stable |
| 2026-09-29 | Office, then open room | Sonnet 5.5 vs Sonnet 5 (typed and blind spoken); local Qwen3-VL on Alien3; greeting newcomers | Sonnet 5.5 chosen (about equal spoken, faster first words typed); local model 2x faster but describes without looking; greeting passes: picked up at 2.9 m, head turns at once, speech ~2 s later; head reflexes and face tracking only while someone is in view |
| 2026-10-01 | Office | 0.4.0 checklist: autostart, sharp photos, neutral pose, look-back | Autostart verified after a reboot; photos sharp (400-1411 vs 76-200); two bugs fixed on the robot: an old photo described as the current view, and a paused face tracker pulling the head back before the shot (tracking now held off) |
| 2026-10-06 (planned) | Open room, with people | System one in the loop: command router, addressee gate, camera frame stream, session records | Plan: `docs/HANDOFF.md`; tracking [#22](https://github.com/mfbergmann/PepperEvolution/issues/22) |

## Session records

Every robot session is recorded in full (host log, utterance audio, photos, bridge log) and reviewed afterwards; findings become issues. The records hold real people's voices and images, so they stay on the host machine and never go into git or issues. Where each session's records are: `docs/HANDOFF.md`, "Session records".
