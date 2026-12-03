---
id: 27
title: "Append to a shared project-memory file lost because a parallel thread rewrote the file minutes later"
status: open
type: open-source
skill: []
proposes_skill: []
target_file: ["project memory upkeep rule (instructions file)"]
siblings_checked: "none — target is a project memory store, not a skill; belongs to no skill family"
area: "writing to memory files shared by several concurrent threads"
date: 2026-12-03
session_context: "Mail check thread appended a status line to a shared memory file; another thread rewrote the same file shortly after and the line vanished"
parked_until:
resolved:
resolution:
reference:
commands_verified: none
---

**Issue:** A line appended with `cat >>` to a shared memory file was gone minutes later: a parallel thread had written the whole file from its own older copy (last write wins). Noticed only because a follow-up edit's grep came back 0.

**Suggested improvement:** After every write to a shared file, wait ~10 s and re-read the tail to confirm the line is still there; prefer one file per thread/date over one growing shared file.

**Principle:** In a store shared by concurrent writers without locking, a successful write is not a durable write: verify by re-reading after a delay, and design for append-only per-writer files.
