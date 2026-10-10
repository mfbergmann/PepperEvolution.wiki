# PepperEvolution

Welcome to the PepperEvolution wiki!

An off-board mind for a SoftBank Pepper robot. A small bridge on the robot exposes its hardware as safe, bounded endpoints; a host application listens, sees and decides with Claude, and speaks and moves through Pepper. The goal is **presence**: a robot that is attentive, consistent and responsive enough to feel like someone in the room.

**Current version: 0.7.0** (pre-1.0, 2026-10-09: conversation fixes, pointing, the camera fallback, a watchdog, initiative). See [[Versions]].

## Where things stand

| Milestone | Status |
|-----------|--------|
| M0 First live session | ✅ complete (2026-09-22) |
| M1 Reactive layer | ✅ working on the robot, including the command router (actions about 0.25 s after the transcript); tuning open |
| M2 Voice input | ✅ working on the robot (first word about 2 s after the transcript); waiting for cut-off sentences and shorter replies built in 0.7.0, robot test next; side talk with two people and barge-in open |
| M3 Vision grounding | 🟡 sharp photos and the handshake done; come to me (camera fallback), pointing and look at a point built in 0.7.0, robot test next; follow me open |
| M4 World model | 🟡 who is in view, greetings and camera judgements verified on the robot; **memory built in 0.6.0** (pose, people out of view, voice direction, scene notes, recall), a first slice of initiative in 0.7.0 (opt-in); robot test next |
| M5 Memory and people | 🟡 long-term store with consent and "forget me" built in 0.6.0; identity (opt-in) open |
| M6 Robustness and operations | 🟡 bridge autostart and session records done; watchdog built in 0.7.0, robot test next |

Details: [[Roadmap]] · live tracking: [milestones](https://github.com/mfbergmann/PepperEvolution/milestones) and [issues](https://github.com/mfbergmann/PepperEvolution/issues)

## Pages

- [[Roadmap]]: milestones, goals and what is left
- [[Architecture]]: the design in brief (memory: [docs/MEMORY.md](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/MEMORY.md))
- [[Test sessions]]: what was tested on the robot and what it found
- [[Versions]]: numbering and history

## In the repository (the source of truth)

- [README](https://github.com/mfbergmann/PepperEvolution#readme) · [Getting started](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/GETTING_STARTED.md) · [Architecture](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ARCHITECTURE.md) · [Roadmap](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/ROADMAP.md) · [Safety ledger](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/SAFETY.md) · [Bridge API](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/BRIDGE_API.md) · [Handoff notes](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/HANDOFF.md) · [Research notes](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/RESEARCH_2026-09.md) · [Changelog](https://github.com/mfbergmann/PepperEvolution/blob/main/CHANGELOG.md)

Running it yourself: [setup profiles](https://github.com/mfbergmann/PepperEvolution/blob/main/docs/SETUP_PROFILES.md) (cloud models only, or with a local GPU machine for fast judgements).
