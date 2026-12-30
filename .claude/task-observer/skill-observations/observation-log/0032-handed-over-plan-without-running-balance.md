---
id: 32
title: "A long purchase plan handed to a person had no running balance, so two overshoots stayed unnoticed until the budget was gone"
status: open
type: open-source
skill: []
proposes_skill: [decision-double-check]
target_file: []
siblings_checked: "none"
area: "handing a multi-step, budgeted plan to a person for manual execution"
date: 2026-12-29
session_context: "Purchase plan for an upgrade tree in a mobile game, about 65 manual purchases from a list"
parked_until:
resolved:
resolution:
reference:
commands_verified: "none"
---

**Issue:** The plan was correct (all prices matched two independent sources), but the person executed it by hand and bought one item to its maximum instead of level 1, and another five levels too far. That used a quarter of the budget. The list showed only a balance per section and no warning at the steps where the next click costs many times more. The person concluded that the calculation was wrong.

**Suggested improvement:** For manual plans with a budget, print the expected balance after every spending step, mark the steps where overshooting is expensive with an explicit stop note and the cost of the mistake, and say "stop if the number does not match".

**Principle:** A plan carried out by hand needs a check value at each step and a warning where one extra click is expensive. Otherwise a small slip is only found when the budget is gone.
