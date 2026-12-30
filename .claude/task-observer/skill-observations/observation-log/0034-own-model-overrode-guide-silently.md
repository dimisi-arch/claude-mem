---
id: 34
title: "Own model overrode a proven setup without telling the user about the contradiction"
status: open
type: open-source
skill: []
proposes_skill: [decision-double-check]
target_file: []
siblings_checked: "none"
area: "reporting conflicts between sources in a recommendation"
date: 2026-12-30
session_context: "Upgrade plan for a mobile game deck, user changed the plan on their own"
parked_until:
resolved:
resolution:
reference:
commands_verified: "none"
---

**Issue:** The guide used as proof for the deck unlocks both abilities of one die. An own simulation rated them near zero, so the plan left them out. The answer cited the guide but did not mention the deviation. The user noticed the missing ability in play and bought it, at the cost of about 19 percent damage per hit that a stated trade-off could have avoided.

Follow-up the same day: the simulation had also modelled the ability wrongly (it kept the wrong die type). A guide written for this exact build described the real effect; corrected, the ability is worth about 5 to 7 percent, not zero.

**Suggested improvement:** Before handing over a plan, compare it with the setup cited as evidence, item by item. List every deviation with its reason and price, and let the user decide.

**Principle:** When an own calculation contradicts the source cited as proof, the contradiction is part of the answer.
