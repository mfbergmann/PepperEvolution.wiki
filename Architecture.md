# Architecture in brief

Full version: [docs/ARCHITECTURE.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ARCHITECTURE.md).

- **Pepper** runs a thin bridge (Python 2.7, NAOqi 2.5) that exposes its hardware as bounded endpoints and enforces every safety limit itself: sonar guard, emergency stop, no motion while resting, microphone muted while it speaks.
- **The host** thinks, in four layers that run at different speeds:
  1. **Reflexes** (milliseconds, no model): "stop", "be quiet", eye-colour state, fillers.
  2. **Perception** (continuous): speech-to-text (Nemotron), people detection, and fast local judgements on a Creative AI Hub GPU (is this meant for Pepper? which action to start? is someone waving?), all failing open when the GPU is unreachable.
  3. **World model**: our own record of who and what is around, shared by every part.
  4. **Mind**: one conversational model (Claude) that talks and acts. Only the mind speaks.
- **Memory** (0.6.0, [docs/MEMORY.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/MEMORY.md)) has two tiers that share one vocabulary:
  - working memory: the world model, with Pepper's pose, people including those out of view, voice direction, scene notes and a timeline;
  - long-term memory: people who agreed to be remembered, facts and session episodes, with "forget me".
  Everything enters through one function, readers are pure views, and no model is called when memory is read.
- A slow **reflection loop** for initiative: a first slice in 0.7.0, off by default. It reads working memory and hands a short "[Initiative]" turn to the mind, which may say one thing or nothing; there is still one voice.

- An **orchestrator** (started 2026-11-10, [docs/ORCHESTRATOR.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ORCHESTRATOR.md), [#37](https://github.com/mfbergmann/PepperEvolution/issues/37)) makes the routing between these engines explicit and keeps a ledger of it:
  - each turn's route, the engine that answered, what the mind was shown, its cost, and what happened next;
  - a registry of where data may go, default-deny and kept in step with [docs/DATA_FLOWS.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/DATA_FLOWS.md);
  - each session's declared presence: replays to outside services only from sessions where the tester was alone.
  The ledger and the tester's blind marks are the data for learning routing, and later for training a local mind.

Rules: safety lives lowest; nothing waits for a model that does not have to; one voice; state lives in our code, not in a model; camera frames stay in memory at runtime.
