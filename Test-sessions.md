# Test sessions on the robot

Details and numbers are in [docs/HANDOFF.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/HANDOFF.md) and the results sections of [docs/ROADMAP.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ROADMAP.md).

| Date | Where | What | Findings |
|------|-------|------|----------|
| 2026-09-11 | Virtual Pepper (NAOqi desktop build) | Every bridge endpoint against real NAOqi | Three bridge bugs fixed (sonar 0.0, missing awareness stimulus, awareness vs head moves) |
| 2026-09-22 | Office | First contact: all endpoints, events, camera, microphone, emergency stop, touch reactions, first voice | Five hardware-only bugs fixed; voice 7-12 s to first word, cut to 2.6-3.9 s |
| 2026-09-22 | Open public room | Base moves with odometry; model comparison (typed and spoken); speech-to-text recordings | M0 complete; Sonnet 5 medium chosen; recogniser the weak link in noise |
| 2026-09-22 | Offline | Speech-to-text comparison on the recordings | Nemotron streaming chosen (6 % vs 37 % word errors) |
| 2026-09-23 | Office | Nemotron live; people smoothing and "Around you" line | 5/5 spoken prompts heard exactly; people events stable |
