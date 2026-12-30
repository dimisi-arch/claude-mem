---
id: 35
title: "Core assumption of an own formula was never sourced, so purchase advice pointed at a stat with no effect yet"
status: open
type: open-source
skill: []
proposes_skill: [decision-double-check]
target_file: []
siblings_checked: "none"
area: "checking the assumptions behind an own calculation"
date: 2026-12-30
session_context: "Upgrade and play advice for a mobile game deck"
parked_until:
resolved:
resolution:
reference:
commands_verified: "none"
---

**Issue:** The own damage formula multiplied the main damage source by every damage bonus. A guide that had already been downloaded says in plain words that this source ignores those bonuses until a later upgrade. The numbers looked exact, and several rounds of checking only verified costs and sums, never the formula. The user was told to buy a bonus first that has almost no effect for now.

**Suggested improvement:** Before ranking options with an own formula, list its two or three load-bearing assumptions and find a source for each. Mark any without a source as unverified in the answer.

**Principle:** Checking the arithmetic does not check the model. Source the assumption that carries the result first.
