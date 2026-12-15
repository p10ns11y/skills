# AGENTS.md — skills library

**Owner:** the maintainer for this skill library — keep skills portable, composable, and canonical here.

**Canonical remote:** https://github.com/p10ns11y/skills

## Scope

- Edit skills, rules, workflows, and library docs in this repo only.
- Skill bodies are the SoT (`SKILL.md`); depth in `references/` or `examples/`. Procedure text follows [Skill writing style](#skill-writing-style).
- Slash/plugin harnesses live in [p10ns11y/plugins](https://github.com/p10ns11y/plugins) — link, do not vendor.

## Verification

```bash
# Per-skill validators where present (example)
node control-graph/scripts/validate-skill.mjs
node odysseus-navigator/scripts/validate-skill.mjs
```

Meet [QUALITY.md](QUALITY.md) before merge. Catalog and packs: [README.md](README.md).

## Hard nos

- **No secrets / PII** — never commit credentials, tokens, private keys, or personal data.
- **No thecuriousts CI burn** — do not wire CI, dispatch workflows, or push changes that trigger builds in `thecuriousts/*` repos from here.
- **No Reset** — no `git reset --hard`, force-push to shared branches, or context/session resets that discard in-flight work without explicit human approval.
- **Don't delete SoT elsewhere** — this tree owns skill SoT; do not remove canonical copies in sibling repos (e.g. plugins harness, project overlays) — update or link instead.

## Skill writing style

Default for skill procedure text in this library. The quality bar stays in [QUALITY.md](QUALITY.md): third-person `description` with trigger phrases, when / skip, checkable **done_when** (commands, artifacts, or Card fields), guards, and the line budget. Do not paste that bar into a skill again. Where both files say Done when, use the QUALITY.md wording above.

Long English still belongs in `references/` and loads only if the skill body is not enough ([progressive disclosure](QUALITY.md#progressive-disclosure)). A formal header may stay when a symbol carries a rule a sentence cannot.

Copy [author-workflow-skill/templates/SKILL.md](author-workflow-skill/templates/SKILL.md). Load [ste-orwell-writing](ste-orwell-writing/SKILL.md) when you write or edit a skill. Leave an existing skill as it is until a change touches that file.

1. Open with a short **Why this exists** paragraph in plain English.
2. Write each step in ASD-STE100 Simplified Technical English: one instruction per sentence, imperative active voice starting with the verb, 20 words or fewer, one word for one meaning, common concrete words, no idioms or code words, the exact file, command, or value, and the condition first.
3. Under each step, write one line that starts with `Why:` in plain English and gives the reason.
4. Put each warning before the step it guards.
5. End with **Done when:** and the checks that prove the work is finished.

## PR hygiene

Name the harness and tools used. Use [.github/pull_request_template.md](.github/pull_request_template.md).
