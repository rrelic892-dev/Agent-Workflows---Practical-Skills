---
name: bound-the-startup-wait
description: Diagnose a start button or loading screen that intermittently stalls because a required listener or viewport isn't ready.
---

# Bound the startup wait

Trace a fast click and a delayed startup from the local control to request handling and the transition into play. Verify which client and server session you are looking at first. Check each prerequisite independently, including whether a small or transient viewport can prevent initialization.

Where edits are authorized, represent readiness explicitly: the receiver announces it only after attaching the listener. Keep wait and retry paths bounded with a visible fallback or retry state. Treat repeated clicks as one logical start. Preserve normal behavior for fast paths, then test a forced delay, repeated click, tight viewport, and return of ordinary input and camera control.

Distinguish the reproduced startup race from an observed freeze that you have not reproduced. Don't call a timeout fix proof of every freeze.

Example: Start works after waiting five seconds but not on the first click. Delay receiver setup deliberately in a test session and verify the first click isn't silently lost.
