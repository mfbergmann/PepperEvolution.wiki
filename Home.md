# PepperEvolution

Welcome to the PepperEvolution wiki!

An off-board mind for a SoftBank Pepper robot. A small bridge on the robot exposes its hardware as safe, bounded endpoints; a host application listens, sees and decides with Claude, and speaks and moves through Pepper. The goal is **presence**: a robot that is attentive, consistent and responsive enough to feel like someone in the room.

**Current version: 0.8.0, unreleased** (pre-1.0; on the robot since 2026-11-05: beamforming, voice and face identity, side talk, a map, the orchestrator's ledger), plus the work after the 2026-12-04 classroom session, off by default until tested on the robot. See [[Versions]].

## Where things stand

| Milestone | Status |
|-----------|--------|
| M0 First live session | ✅ complete (2026-09-22) |
| M1 Reactive layer | ✅ working on the robot, including the command router (actions about 0.25 s after the transcript); errors on the chest LED and a thinking gesture built 2026-12-05 (opt-in, [#1](https://github.com/tripl-lab/PepperEvolution/issues/1)); tuning open |
| M2 Voice input | ✅ working on the robot (first word about 2 s after the transcript); shorter replies confirmed on the robot (2026-10-20); waiting for cut-off sentences works, end-of-turn pause 1.2 s; beamforming over the four microphones built in 0.8.0 (robot test next); side talk with two people failed on the robot (2026-10-22: Pepper joined in), barge-in open |
| M3 Vision grounding | 🟡 sharp photos and the handshake done; pointing and look at a point work on the robot (2026-10-20); come to me's camera fallback still to test in the open space; follow me open |
| M4 World model | 🟡 who is in view, greetings and camera judgements verified on the robot; **memory built in 0.6.0** (pose, people out of view, voice direction, scene notes, recall), a first slice of initiative in 0.7.0 (opt-in); all on the robot since 2026-10-20. Open: voice direction behind Pepper ([#31](https://github.com/tripl-lab/PepperEvolution/issues/31)), a monitor seen as a person ([#32](https://github.com/tripl-lab/PepperEvolution/issues/32): needs labelled frames first). Built 2026-12-05 after the classroom session (robot test next): voice trust tiers, a search routine, one room model, head pitch for seated rooms, a sync chirp ([#39](https://github.com/tripl-lab/PepperEvolution/issues/39)), and the animation library ([#40](https://github.com/tripl-lab/PepperEvolution/issues/40)). Built in 0.8.0 (robot test next): a map with named places and driving between them ([#36](https://github.com/tripl-lab/PepperEvolution/issues/36)) |
| M5 Memory and people | 🟡 long-term store with consent and "forget me" built in 0.6.0 and working on the robot (2026-10-20); face identity across encounters (opt-in) wanted next |
| M6 Robustness and operations | 🟡 bridge autostart and session records done; watchdog on the robot since 2026-10-20 (a killed bridge back in 11 s); a likely cause of the 2026-10-27 cold-boot failure (a stale PID file) fixed 2026-12-05 ([#35](https://github.com/tripl-lab/PepperEvolution/issues/35), cold boot to confirm) |
| M7 Orchestrator and a local mind ([#37](https://github.com/tripl-lab/PepperEvolution/issues/37)) | 🟡 ledger, data registry and routing as pure functions built 2026-11-10 (routing recomputed on all recorded sessions: no change); robot check next, then evaluation and learned routing; a local mind trained on Alliance GPUs later. Sonnet stays the mind (DeepSeek on Brine lost the blind marks 7 to 12) |

Details: [[Roadmap]] · live tracking: [milestones](https://github.com/tripl-lab/PepperEvolution/milestones) and [issues](https://github.com/tripl-lab/PepperEvolution/issues)

## Pages

- [[Roadmap]]: milestones, goals and what is left
- [[Architecture]]: the design in brief (memory: [docs/MEMORY.md](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/MEMORY.md))
- [[Test sessions]]: what was tested on the robot and what it found
- [[Versions]]: numbering and history

## In the repository (the source of truth)

- [README](https://github.com/tripl-lab/PepperEvolution#readme) · [Getting started](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/GETTING_STARTED.md) · [Architecture](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/ARCHITECTURE.md) · [Orchestrator](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/ORCHESTRATOR.md) · [Where data goes](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/DATA_FLOWS.md) · [Roadmap](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/ROADMAP.md) · [Safety ledger](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/SAFETY.md) · [Bridge API](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/BRIDGE_API.md) · [Handoff notes](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/HANDOFF.md) · [Research notes](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/RESEARCH_2026-09.md) · [Changelog](https://github.com/tripl-lab/PepperEvolution/blob/main/CHANGELOG.md)

Running it yourself: [setup profiles](https://github.com/tripl-lab/PepperEvolution/blob/main/docs/SETUP_PROFILES.md) (cloud models only, or with a local GPU machine for fast judgements).
