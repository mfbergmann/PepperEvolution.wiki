# Roadmap

Summary of [docs/ROADMAP.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ROADMAP.md), which has the full detail and test results. Open work is tracked as [issues by milestone](https://github.com/mfbergmann/PepperEvolution/milestones).

## M0: First live session ✅
The bridge runs on Pepper, every endpoint answers, one AI conversation works end to end. Done 2026-09-22, including base moves checked with odometry. Five bugs found only on hardware were fixed (deploy path, emergency-stop rest, looping animations, speech stop, microphone frame size).

## M1: Reactive layer ✅ (tuning open)
Pepper looks alive while the model thinks, without a model call: "stop" / "be quiet" / "look at me" handled locally, eye colours for listening / thinking / speaking, spoken fillers, head tracking, spoken touch reactions.
Open: [chest LED and idle gesture, tuning on the robot](https://github.com/mfbergmann/PepperEvolution/milestone/2).

## M2: Voice input ✅ (latency open)
People talk to Pepper through its own microphone; Pepper does not hear itself. NVIDIA Nemotron streaming recogniser chosen (6 % word errors in a noisy room against 37 % before); Sonnet 5 at medium effort chosen for spoken turns.
Open: [under 2 s from end of speech, barge-in, fine-tuning on the lab's voices](https://github.com/mfbergmann/PepperEvolution/milestone/3).

## M3: Vision grounding
Act on what Pepper sees: turn to a point in a photo, check the result of an action with a photo, depth for distances.
Sharp photos done 2026-10-01 (verified on the robot). Next: follow me ([#18](https://github.com/mfbergmann/PepperEvolution/issues/18)).
Open: [all](https://github.com/mfbergmann/PepperEvolution/milestone/4).

## M4: World model 🟡
Pepper knows what is around it between turns. Done: debounced people events with distance and gaze, and an "Around you" sentence in the model's context every turn.
Greeting newcomers done 2026-09-29 (tested on the robot; head turns to newcomers, face tracking while someone is in view). Open: [Creative AI Hub server, periodic vision pass, detail tool](https://github.com/mfbergmann/PepperEvolution/milestone/5).
Tested 2026-10-03: local decision models (Ollama's Nimble and Clef Flash on the Creative AI Hub) judge the situation before Claude is called: addressed to Pepper? 21/22 in under 0.1 s; four questions about a camera frame in 0.15-0.25 s; picking Pepper's first action from a spoken command 26/28 with no false actions ([#20](https://github.com/mfbergmann/PepperEvolution/issues/20), [#21](https://github.com/mfbergmann/PepperEvolution/issues/21)).

## M5: Memory and people
Remember who Pepper met and what was said, across sessions; recognise returning people.
Open: [all](https://github.com/mfbergmann/PepperEvolution/milestone/6).

## M6: Robustness and operations
Bridge autostart and watchdog, per-turn latency budget, session recording.
Bridge autostart at boot done 2026-10-01 (verified after a reboot); watchdog still open.
**Priority:** every robot session is recorded and reviewed; real interactions are the main source of fixes ([#16](https://github.com/mfbergmann/PepperEvolution/issues/16)). Done: full host log (transcripts, what Pepper says, tool results), utterance audio, photo log. Next: one folder per session, a per-turn record with timings, and a review script.
Open: [all](https://github.com/mfbergmann/PepperEvolution/milestone/7).

## 1.0
Pepper can be left running in the lab as a presence: M4 and M5 done and a week of unattended daily use without a safety incident or restart.
