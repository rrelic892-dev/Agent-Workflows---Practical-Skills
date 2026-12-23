---
name: separate-aim-from-weight
description: Compare stock and weighted first-person cameras without changing aim sensitivity to fake weight.
---

# Separate aim from weight

Keep a reversible stock comparison. Match sensitivity, input path, and viewport. Check slow turns, a quick half-turn and stop, and a reversal. Record final angular travel separately from movement after the mouse stops. If the brief is immediate aim, keep settling on the visible body rather than continuing to rotate aim.

Check that the same interaction target is reachable in both modes and that camera behavior returns normally after a menu or respawn. If the setting is per player, verify a second client doesn't inherit it. Scripted input can demonstrate travel and drift; report physical mouse feel separately and leave it open if no person tried it.

Example: Two modes land at the same final angle, but one turns past a door prompt after release. Matching endpoints does not pass the stop test.
