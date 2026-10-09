# Roadmap

Summary of [docs/ROADMAP.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ROADMAP.md), which has the full detail and test results. Open work is tracked as [issues by milestone](https://github.com/mfbergmann/PepperEvolution/milestones).

## M0: First live session ✅
The bridge runs on Pepper, every endpoint answers, one AI conversation works end to end. Done 2026-09-22, including base moves checked with odometry. Five bugs found only on hardware were fixed (deploy path, emergency-stop rest, looping animations, speech stop, microphone frame size).

## M1: Reactive layer ✅ (tuning open)
Pepper looks alive while the model thinks, without a model call: "stop" / "be quiet" / "look at me" handled locally, eye colours for listening / thinking / speaking, spoken fillers, head tracking, spoken touch reactions, the head turning to newcomers.
Command router (0.5, [#21](https://github.com/mfbergmann/PepperEvolution/issues/21)): a local decision model picks the first physical action from a spoken command and it starts about 0.25 s after the transcript while Claude prepares the words; on the robot 2026-10-08, 32 actions with one wrong.
Open: [chest LED and idle gesture, tuning on the robot](https://github.com/mfbergmann/PepperEvolution/milestone/2).

## M2: Voice input ✅ (latency open)
People talk to Pepper through its own microphone; Pepper does not hear itself. NVIDIA Nemotron streaming recogniser chosen (6 % word errors in a noisy room against 37 % before); Sonnet 5.5 at medium effort chosen for spoken turns (2026-09-29). Addressee gate (0.5): side talk gets no reply; alone with Pepper, everything in a conversation is answered.
Open: [side talk with two people and what Pepper said (#25), cut-off sentences (#26), shorter replies, under 2 s from end of speech, barge-in, fine-tuning on the lab's voices](https://github.com/mfbergmann/PepperEvolution/milestone/3).

## M3: Vision grounding
Act on what Pepper sees: turn to a point in a photo, check the result of an action with a photo, depth for distances.
Sharp photos done 2026-10-01 (verified on the robot); handshake that holds and notices being taken (2026-10-08). Open: come to me ([#24](https://github.com/mfbergmann/PepperEvolution/issues/24)), pointing ([#28](https://github.com/mfbergmann/PepperEvolution/issues/28)), follow me ([#18](https://github.com/mfbergmann/PepperEvolution/issues/18)).
Open: [all](https://github.com/mfbergmann/PepperEvolution/milestone/4).

## M4: World model 🟡
Pepper knows what is around it between turns. Done: debounced people events with distance and gaze, and an "Around you" sentence in the model's context every turn.
Greeting newcomers done 2026-09-29 (tested on the robot; head turns to newcomers, face tracking while someone is in view). Open: [Creative AI Hub server, periodic vision pass, detail tool](https://github.com/mfbergmann/PepperEvolution/milestone/5).
Local decision models (Ollama's Nimble and Clef Flash on the Creative AI Hub) judge the situation before Claude is called ([#20](https://github.com/mfbergmann/PepperEvolution/issues/20)): built in 0.5 and verified on the robot 2026-10-08 (addressee gate, command router, camera judgements about once a second; a wave gets a reply about 3.6 s later).
**Memory, built in 0.6.0** ([design](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/MEMORY.md), [#29](https://github.com/mfbergmann/PepperEvolution/issues/29)), not yet on the robot:
- Pepper's pose and people remembered out of view ([#27](https://github.com/mfbergmann/PepperEvolution/issues/27)); replayed on the 2026-10-08 sessions, the direction was predicted within a median of 7°.
- Where a voice came from ([#12](https://github.com/mfbergmann/PepperEvolution/issues/12), [#24](https://github.com/mfbergmann/PepperEvolution/issues/24)).
- Scene notes ([#11](https://github.com/mfbergmann/PepperEvolution/issues/11)).
- A recall tool over a timeline of what just happened.

## M5: Memory and people 🟡
Remember who Pepper met and what was said, across sessions; recognise returning people.
Long-term store built in 0.6.0 ([#13](https://github.com/mfbergmann/PepperEvolution/issues/13)): people who agreed to be remembered (consent checked against what Pepper heard), facts, session episodes, 90-day expiry, "forget me". Identity, opt-in, comes next ([#14](https://github.com/mfbergmann/PepperEvolution/issues/14)).
Open: [all](https://github.com/mfbergmann/PepperEvolution/milestone/6).

## M6: Robustness and operations
Bridge autostart and watchdog, per-turn latency budget, session recording.
Bridge autostart at boot done 2026-10-01 (verified after a reboot); watchdog still open.
Every robot session is recorded and reviewed; real interactions are the main source of fixes. Done in 0.5 ([#16](https://github.com/mfbergmann/PepperEvolution/issues/16)): one folder per session with logs, audio, photos and a per-turn record with timings and decisions, and a review script.
Open: [all](https://github.com/mfbergmann/PepperEvolution/milestone/7).

## 1.0
Pepper can be left running in the lab as a presence: M4 and M5 done and a week of unattended daily use without a safety incident or restart.
