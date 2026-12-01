---
description: Bulk quiz — n questions from one random exercise category, corrected afterwards
argument-hint: "[number of questions]"
---
Read .pi/skills/greek-tutor/SKILL.md first and obey its limits strictly.

Run a bulk quiz of ${1:-10} questions:

1. Randomly choose ONE exercise category: verb conjugation, noun articles, declension (nom/acc/gen), adjective agreement, comparatives/relative superlative, fill-in-the-blank, translation (pick one direction, Dutch↔Greek), or question words. Every question in this quiz comes from that single category.
2. Read whichever vocabulary files in vocabulary/processed/ you need; pick words spread across the whole files.
3. Tell me which category you chose, then present ALL questions at once as a numbered list. Do not reveal any answers yet.
4. Wait until I have answered all of them (numbered). Then correct each answer one by one, briefly, per the skill (in Dutch), and finish with a summary: total correct out of ${1:-10}, plus the items to review with their correct forms.
