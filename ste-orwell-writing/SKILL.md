---
name: ste-orwell-writing
description: >-
  Writes each skill step in ASD-STE100 Simplified Technical English and writes
  each reason in plain English. Use when you author or edit a SKILL.md, when
  the user asks for STE, Simplified Technical English, Orwell plain English,
  a Why this exists opening, or a Why line under each step, or when the user
  runs /ste-orwell-writing.
---

# STE steps and plain-English reasons

## Why this exists

SI readers act on the steps. The steps cannot name every case. A short reason in plain English tells the reader what the step is for, so they can judge a case the steps miss. ASD-STE100 Simplified Technical English gives each step one checkable shape: one instruction, the verb first, few words, one word for one meaning. Plain English for the reason follows Orwell: short words, active voice, and no extra word.

## When / skip

| Use | Skip |
|-----|------|
| You write or edit a `SKILL.md` procedure | The file is not a skill and the user did not ask for this style |
| The user asks for STE, plain-English reasons, or `/ste-orwell-writing` | A formal symbol in a header already carries a rule a sentence cannot carry. Keep that symbol. Write the steps in this style. |

## Steps

Warning: If [AGENTS.md](../AGENTS.md) or [QUALITY.md](../QUALITY.md) already states the same rule, keep that wording. Do not add a second copy.

1. Read `AGENTS.md` and `QUALITY.md` before you write the skill.
   Why: Those files already set the bar. A second copy of the same rule will disagree with the first.

2. Copy `author-workflow-skill/templates/SKILL.md` when you start a new skill.
   Why: The template already has the headings, so this style is what you get if you do not invent a new shape.

3. Write one short paragraph under the heading "Why this exists".
   Why: The reader needs the intent in plain English before the steps.

4. Write each step as one sentence.
   Why: One action per sentence is easy to follow and easy to check.

5. Start each step sentence with the verb.
   Why: The reader sees the action first.

6. Keep each step sentence to 20 words or fewer.
   Why: A short sentence stays one instruction.

7. Use one word for one meaning in each step.
   Why: Two words for the same thing make the check unclear.

8. Use common concrete words in each step.
   Why: A concrete word names the file, command, or value the reader must use.

9. Name the exact file, command, or value in the step.
   Why: The reader should not have to guess which one you mean.

10. Put the condition first when the step depends on a condition.
    Why: The reader must see when to stop or skip before they act.

11. Write each warning before the step it guards.
    Why: A warning that follows the step comes after the reader has acted.

12. Write one line under each step that starts with "Why:".
    Why: The reason covers the case the step does not name.

13. Write each Why line in plain English.
    Why: The step says what to do. The reason says why, in words a person can judge.

14. End with the heading "Done when:" and list the checks that prove the work is finished.
    Why: QUALITY.md already requires a checkable done_when (commands, artifacts, or Card fields). These checks are that requirement.

## Do not

| Avoid | Do this |
|-------|---------|
| An idiom or a code word in a step | A common concrete word |
| A step that hides a second action | One instruction in that sentence |
| A reason written as a second command | A Why line that states the intent |
| A copy of the QUALITY.md bar inside the skill | A link to [QUALITY.md](../QUALITY.md) |

## Related

- [AGENTS.md](../AGENTS.md) skill writing style
- [author-workflow-skill](../author-workflow-skill/SKILL.md)
- [QUALITY.md](../QUALITY.md)

## Done when:

- The skill opens with "Why this exists" in plain English.
- Each numbered step is one imperative sentence of 20 words or fewer.
- Each step has one line that starts with `Why:`.
- Each warning sits before the step it guards.
- The skill ends with "Done when:" and checks a reader can run or inspect.
- The skill does not repeat a rule that `AGENTS.md` or `QUALITY.md` already states.
