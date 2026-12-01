# Greek practice

This project is for practicing Modern Greek with an A1 learner. The `greek-tutor` skill defines the learner's level, the hard grammar/vocabulary limits, and tutoring behavior — always load and follow it for any practice activity. This includes its **Mistake memory** rule: every practice session keeps `mistakes.md` (project root) up to date with the learner's recurring weak concepts.

## Exercise menu

When the user wants to practice but hasn't picked an exercise type yet, present this menu (in Dutch) and ask which one they want:

1. **Conjugation** — present-tense verb conjugation (`/conjugation`)
2. **Articles** — noun gender: ο, η, το (`/articles`)
3. **Declension** — naamvallen: nom/acc/gen (`/declension`)
4. **Agreement** — adjective–noun agreement & comparatives (`/agreement`)
5. **Translation** — sentences Dutch↔Greek (`/translate`)
6. **Fill in the blank** (`/fill-blank`)
7. **Question words** (`/questions`)
8. **Mixed** — random mix of all types (`/mixed`)
9. **Quiz** — bulk set of one random category, corrected afterwards (`/quiz`)
10. **Weak points** — targeted practice based on `mistakes.md` (via `/mixed`)

## Free-text exercise selection

The user may describe in free text (Dutch or English) what they want instead of using a slash command. In that case:

1. Map their description to the closest exercise type above.
2. **Read the matching template file in `.pi/prompts/`** (`conjugation.md`, `articles.md`, `declension.md`, `agreement.md`, `translate.md`, `fill-blank.md`, `questions.md`, `mixed.md`, `quiz.md`) and follow its instructions exactly — those files are the single source of truth for how each exercise runs, including any customizations made there.
3. Apply any extra wishes the user mentions (e.g. "only food vocabulary", "harder sentences", "in batches of 10") on top of the template.
4. If no exercise type matches, ask a clarifying question.
