---
name: read-only-what-matters
description: Collect the project context a task actually needs without spending the session rereading unrelated logs. Not for a requested full audit.
---

# Read only what matters

Start with required instructions, one current handoff, and the part of the project the request affects. Use the last verified revision and a diff or targeted search to see what changed. Read the relevant callees, assets, or tests where a shared dependency could invalidate the change.

Expand only when you hit contradictory state, an unclear owner, or a missing dependency. Have helpers work from a narrow brief and return the observation that changes a decision, not a transcript. If a required source is unavailable, say what was skipped. A filtered scan is not a full review.

Example: Fixing one confirmation button doesn't require loading the entire design history. It does require checking the current panel, its shared style, and the nearby cancel path.
