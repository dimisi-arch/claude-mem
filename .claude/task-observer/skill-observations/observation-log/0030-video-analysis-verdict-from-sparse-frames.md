---
id: 30
title: "Sparse overview frames made a deliberate action look like a mistake; dense sampling of one status area reversed it"
status: open
type: open-source
skill: [watch]
proposes_skill: []
target_file: []
siblings_checked: "none"
area: "analysing long recordings from sampled frames"
date: 2026-12-29
session_context: "Reviewing a user's eight minute screen recording for improvement tips"
parked_until:
resolved:
resolution:
reference:
commands_verified: "ffmpeg crop plus tile of one status bar every 2 s: run, produced readable sheets"
---

**Issue:** One frame every 20 seconds suggested that the user hoarded a resource for minutes. A cropped strip of the status bar every 2 seconds showed that a time-limited bonus was doubling the saved amount, so part of the saving was right. The same strip also exposed the real problem, long stretches in which a counter never changed.

**Suggested improvement:** For "what can I do better" questions on a recording, add a second pass: crop the areas that hold numbers or timers, sample them every 1 to 2 seconds into tiled sheets, and read the changes before judging. Overview frames only locate topics.

**Principle:** Judge behaviour over time from a dense series of the relevant values, not from sparse snapshots.
