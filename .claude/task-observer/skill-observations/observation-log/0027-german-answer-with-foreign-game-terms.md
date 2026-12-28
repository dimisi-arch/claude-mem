---
id: 27
title: "German answer kept foreign product terms untranslated, so the user could not follow it"
status: open
type: internal
skill: [voice-summary]
proposes_skill: []
target_file: ["CLAUDE.md (Carried-over session state: answer in German)"]
siblings_checked: "none: voice-summary belongs to no registered skill family"
area: "language of answers, images and voice messages"
date: 2026-12-28
session_context: "Deck and skill tree guide for a mobile game"
parked_until:
resolved:
resolution:
reference:
commands_verified: none
---

**Issue:** The answer, two images and the voice message were in German, but item names, stat names and labels stayed in English. The user asked for everything again in German to be able to understand it. The voice check had also flagged the English names as misheard.

**Suggested improvement:** Extend the "answer in German" rule: translate product and game terms by meaning in text, images and audio, and give the original term once in a small glossary so it can still be found in the app. In voice-summary, treat a foreign name flagged by the check as a cue to translate it.

**Principle:** Answering in the reader's language includes the domain terms; keep originals only as a lookup aid.
