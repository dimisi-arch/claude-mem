---
id: 28
title: "Recommendation reversed twice because irreversible-step risk and unused resources were checked only on request"
status: open
type: open-source
skill: []
proposes_skill: [decision-double-check]
target_file: []
siblings_checked: "none"
area: "advice with an irreversible step and a limited budget"
date: 2026-12-29
session_context: "Planning purchases in a branching upgrade tree for a mobile game, two currencies; repeated in a later session part when the full plan was rebuilt"
parked_until:
resolved:
resolution:
reference:
commands_verified: "none"
---

**Issue:** The advice on resetting an upgrade tree went from "no" to "yes, if refunded" to "no". The user had to ask for a second look. That pass found three things the earlier answer missed: a reported loss risk tied to the reset, locked nodes with hidden conditions, and options payable at once with the currency the user had left over.

Second instance: the rebuilt full plan again spent only one currency to the limit and told the user to save the other. A review requested by the user found two useful items that cost only the leftover currency.

**Suggested improvement:** Before recommending an irreversible step, run three checks: search for reported losses of that exact step, test every item in the plan against its unlock conditions, and list what the leftover resources can buy right now. Give the reversible route first. Make the leftover check part of the planning script (list every reachable item payable with what remains), so it runs without being remembered.

**Principle:** Advice that includes an irreversible step needs a risk search and a check of the reversible alternative before it is given, not after the user asks for a review.

**Further instance (2026-12-29, playing guide for the same game):** The in-round upgrade order and the board layout were given from general guide text. Computing gain per point spent later showed that one recommended upgrade was among the weakest, and a frame from the user's own recording showed that part of the layout was away from the enemy path. Both inputs were available from the start. Rank spending advice by computed gain per cost, and check layouts against the user's own screen, before giving either.
