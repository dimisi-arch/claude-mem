---
id: 31
title: "Plan checks passed repeatedly because they reused the plan's own wrong rule assumption"
status: open
type: open-source
skill: []
proposes_skill: [decision-double-check]
target_file: []
siblings_checked: "none"
area: "verifying a generated plan against the real system"
date: 2026-12-29
session_context: "Purchase plan for a branching upgrade tree in a mobile game, two requested review passes, user found the error in the live game"
parked_until:
resolved:
resolution:
reference:
commands_verified: "none"
---

**Issue:** The planner assumed that a node with two prerequisites opens after one of them. Two explicit review passes reported "all paths open" because the checker used the same assumption. The user hit locked nodes. Evidence was available the whole time: the reference simulator's source requires all prerequisites, and the user's own screenshots showed every two-prerequisite node bought with both. The same screenshots also revealed two links missing from the data set.

**Suggested improvement:** Before validating a plan, list the rules the checker relies on (unlock logic, costs, limits) and confirm each one against a source outside the planner: reference implementation, screenshot, or a known valid state. Run the checker on that known state as well.

**Principle:** A check that shares its assumptions with the thing it checks proves consistency, not correctness. Confirm the rules from an independent source first.
