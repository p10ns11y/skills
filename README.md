# Agent Skills Library

**After losing and winning many battles — and winning the war — these are the playbooks that survived.**

Not blog-post advice. Not "best practices" copied from docs. Each skill here is a scar from something that actually broke: agents that overwrote each other's work, context windows that ate the budget before the fix landed, a CV promote that almost hit production, supply-chain installs that looked clean until they weren't. The wins got encoded. The losses became guardrails.

This is a library of [Cursor Agent Skills](https://cursor.com/docs/context/skills) (also usable with Grok, Continue, and other agentic tools) for **token-efficient context**, **safe multi-agent orchestration**, **supply-chain hardening**, and **self-guarded autonomous workflows**.

Each directory is a self-contained skill with a `SKILL.md` frontmatter (`name`, `description`) that agents use for discovery and routing.

**Quality bar:** [QUALITY.md](QUALITY.md) · **Formal dialect kernel:** [formal/AppGenMathPhyLang.kernel.md](formal/AppGenMathPhyLang.kernel.md) · **Portable workflows:** [workflows/](workflows/) · **Archived distill stubs:** [archive/distill/](archive/distill/README.md)

## Why these skills exist

Most agent failures are not model failures. They are **context**, **coordination**, and **guardrail** failures — the kind you only recognize after you've paid for them once.


| Problem | What we lost | What the skill encodes |
| ------- | ------------ | ---------------------- |
| Context window bloat on large repos | Hours re-explaining the same codebase every turn | [ai-optimization](ai-optimization/SKILL.md) — relevance scoring, compression, strict budgets |
| One-shot help that doesn't compound | Same architectural mistakes, session after session | [architecture-synthesis](architecture-synthesis/SKILL.md) — synthesis + surplus (Q > 1); was `fusion-sage` |
| Parallel agents overwriting each other | Merged garbage, lost work, `cp` disasters | [git-worktrees](git-worktrees/SKILL.md) + [agent-orchestrator](agent-orchestrator/SKILL.md) |
| Dual-actor cognitive strain (human + AI) | Transcript dumps at HITL, context thrash, serializing agents to human WM limits | [rules/clt-dual-load.mdc](rules/clt-dual-load.mdc) pre-filter + [control-graph](control-graph/SKILL.md) A8 / [clt-load-balance.md](control-graph/references/clt-load-balance.md) |
| Blank-sheet / epistemic emptiness | Overconfident ReAct, auto-approve when unknown is auth | [eva-emptiness](eva-emptiness/SKILL.md) (+ Grok plugin in `../plugins/eva-emptiness`) |
| Hubris / decade-long wandering / over-clever loops | Fashion rewrites, golden cages, prod scars, ships that never reach Ithaca | [odysseus-navigator](odysseus-navigator/SKILL.md) — judgment plane; CG Outer + EVA Inner stay owners |
| Unsafe autonomous actions | Near-misses on CV writes, runaway API spend | [finder-reactor](finder-reactor/SKILL.md) + [cv-promote-guard](cv-promote-guard/SKILL.md) |
| npm supply-chain risk | "Audit clean" installs that still weren't safe | [fix-dependency-security](fix-dependency-security/SKILL.md) |
| Leaving the agent to jot a note | Broken flow, forgotten captures | [premflow](premflow/SKILL.md) skill → full plugin at `https://github.com/p10ns11y/plugins` (premflow/) (`/note` `/focus` `/journal`) |

**Philosophy:** Fission keeps you fast. Fusion makes you unstoppable. Guards are what you add after you almost didn't need them.

---

## Quick start

### 1. Clone

```bash
git clone <this-repo> ~/skills   # or fork and clone yours
cd ~/skills
```

### 2. Install for Cursor

**Global** (available in every project):

```bash
mkdir -p ~/.cursor/skills
for skill in ai-optimization architecture-synthesis agent-orchestrator control-graph git-worktrees master-planner; do
  ln -sf "$(pwd)/$skill" ~/.cursor/skills/$skill
done
# optional rules
ln -sf "$(pwd)/rules/control-graph.mdc" ~/.cursor/rules/control-graph.mdc 2>/dev/null || true
ln -sf "$(pwd)/rules/master-planner.mdc" ~/.cursor/rules/master-planner.mdc 2>/dev/null || true
# CLT DualLoad pre-filter (alwaysApply: true) — injects A8 before heavy work
ln -sf "$(pwd)/rules/clt-dual-load.mdc" ~/.cursor/rules/clt-dual-load.mdc 2>/dev/null || true
```

**Per-project** (share with teammates via repo):

```bash
mkdir -p .cursor/skills .cursor/rules
ln -sf /path/to/skills/ai-optimization .cursor/skills/ai-optimization
# CLT DualLoad pre-filter (recommended with any multi-agent / HITL pack)
ln -sf /path/to/skills/rules/clt-dual-load.mdc .cursor/rules/clt-dual-load.mdc
```

Cursor discovers skills from `~/.cursor/skills/` and `.cursor/skills/`. The agent loads them when the task matches the skill's `description`. Rules under `.cursor/rules/` (or `~/.cursor/rules/`) inject always-on pre-filters such as CLT DualLoad.

### 3. Install for Grok / other agents

```bash
mkdir -p ~/.grok/skills
ln -sf "$(pwd)/ai-optimization" ~/.grok/skills/ai-optimization
# repeat for skills you need
```

Point your project's `AGENTS.md` (or equivalent) at the active skill set and verification commands.

### 4. Optional — project overlays

Skills are **portable by default**. Repo-specific tuning (relevance scoring, fusion targets, devcontainer starters) lives in [examples/](examples/README.md) — copy overlays into your project rather than editing skill bodies.

---

## Recommended starter packs

Pick a pack, symlink those skills, add more as needed.


| Pack                            | Skills                                                                                        | Best for                           |
| ------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------- |
| **Context & speed**             | `ai-optimization`, `architecture-synthesis`                                                   | Large codebases, expensive context |
| **Multi-agent delivery**        | `control-feeder`, `agent-orchestrator`, `control-graph`, `git-worktrees`, `concurrent-cli-agents`, `split-to-prs` | Prompt feed, parallel agents, SM+DAG control, PR hygiene |
| **Node supply chain**           | `fix-dependency-security`, `upgrade-packages`, `audit-allow-builds`    | pnpm monorepos, CI hardening       |
| **React / Next frontend**       | `react-client-expert`, `semantic-markup-css`, `project-editor-profile`                        | App Router, a11y, editor sync      |
| **Opportunity finder platform** | `finder-reactor`, `agentic-reactor`, `x-agent-resources`, `cv-promote-guard`, `tauri-agentic` | Tauri + X + LLM autonomous loops   |
| **C / CMake / MVU**             | `explore-repo-readonly`, `mvu-refactor-plan`, `src-tree-reorganize`                           | elomaxz-style refactors            |
| **Strategy & decisions**        | `higher-order-decision-architect`, `bdd-strategizer`, `stellar-spacemap`, `eva-emptiness`, `odysseus-navigator`      | Architecture tradeoffs, blank-sheet / epistemic emptiness, hubris/Ithaca judgment, backlog docs |
| **Master plan / skill packs**   | `master-planner` (+ pack it selects)                                                          | Pull/tweak skills for cwd; Orwell overlays; project ontology |
| **Shell verify workflow**       | `verification-cockpit`, `shell-kernel-ontology`, `stellar-spacemap`, `ai-optimization`, `architecture-synthesis` | `av` tmux cockpits, kernel ontology graph, `coming-next.md` roadmaps |
| **Durable product surfaces**    | `peram_senior_mlai_engineer`, `peram_data_workflows`, `peram_si_native_workflows`, `peram_si_service_harness`, `peram_deterministic_saas`, `peram_infra`, `peram_devex` | Data, SI-native flows, SI service, deterministic SaaS, careful infra, devex. Load the spine plus one profile |


---

## Skill catalog

These aliases stay on disk with discovery off (`disable-model-invocation: true`). Do not symlink them into `~/.cursor/skills`. The live catalog follows.

| Directory | Open this instead |
| --- | --- |
| `looper` | `control-graph` |
| `stellar-roadmap` | `stellar-spacemap` |
| `fusion-sage` | `architecture-synthesis` |
| `supply-chain-harden` | `fix-dependency-security` |
| `archive/distill` | leave archived; do not reinstall |


### Agent orchestration & execution


| Skill                                                       | One-liner                                                                                          |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [agent-orchestrator](agent-orchestrator/SKILL.md)           | Triage single-shot vs full orchestration; briefs, worktrees, independent verification, clean merge |
| [control-graph](control-graph/SKILL.md)                     | Outer state machine/loop + inner DAG or nested loops; budgets, HITL, multi-model routing, CLT DualLoad SoT (was `looper`) |
| [control-feeder](control-feeder/SKILL.md)                   | Pre-graph: rewrite dump → route light / CG Outer / EVA Inner; emit Feed |
| [grok-host-prep](grok-host-prep/SKILL.md)                   | Check/apply Grok Build host knobs (`lsp.json`, `lsp_tools`, MCP commands) |
| [concurrent-cli-agents](concurrent-cli-agents/SKILL.md)     | Run multiple CLI agents safely on isolated worktrees or sandboxes                                  |
| [git-worktrees](git-worktrees/SKILL.md)                     | Safe git worktree usage for agents; commit-then-merge; disk hygiene                                |
| [gt-flow](gt-flow/SKILL.md)                                 | When to use Graphite (`gt`) vs plain branches with agent worktrees                                 |
| [split-to-prs](split-to-prs/SKILL.md)                       | Split a body of work into small, reviewable PRs                                                    |
| [subagent-delegation](subagent-delegation/SKILL.md)         | Delegate readonly exploration with a strict return format                                          |
| [subagent-explore-report](subagent-explore-report/SKILL.md) | Structured readonly repo survey (CMake/MVU, etc.)                                                  |
| [adversarial-audit](adversarial-audit/SKILL.md)             | Independent refute-first review of claimed work before merge                                       |
| [eva-emptiness](eva-emptiness/SKILL.md)                     | Prior→Probe→Simulate→Score→ActOrAsk when the map is missing; plugin + optional `/workflow eva-emptiness` |
| [tidy-commit-push](tidy-commit-push/SKILL.md)               | Privacy-safe staging, conventional commit, optional push                                           |


### Context, intelligence & reactors


| Skill                                       | One-liner                                                                               |
| ------------------------------------------- | --------------------------------------------------------------------------------------- |
| [ai-optimization](ai-optimization/SKILL.md) | Fission engine: relevance scoring, compression, token budgets, progressive disclosure   |
| [architecture-synthesis](architecture-synthesis/SKILL.md) | After fission: cross-file synthesis, surplus (Q>1), optional KG, iron-peak design (was `fusion-sage`) |
| [finder-reactor](finder-reactor/SKILL.md)   | Self-guarded opportunity engine: search → analyze → prep → promote with guards & pauses |
| [agentic-reactor](agentic-reactor/SKILL.md) | Glue patterns for pause-aware autonomous platforms (finder + shell + MCP)               |


### Platform, desktop & tooling


| Skill                                                     | One-liner                                                                      |
| --------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [tauri-agentic](tauri-agentic/SKILL.md)                   | Agentic Tauri apps: MCP tools, command palette, guards in Rust + React         |
| [tauri-ipc-debug](tauri-ipc-debug/SKILL.md)               | Systematic Tauri IPC triage (MVU → invoke → Rust → storage/API)                |
| [devcontainer-hardened](devcontainer-hardened/SKILL.md)   | Minimal hardened `.devcontainer` configs (pinned digests, non-root, cap drops) |
| [project-editor-profile](project-editor-profile/SKILL.md) | Generate VS Code/Cursor settings from `.editor/profile.json`                   |
| [chrome-extension-mv3](chrome-extension-mv3/SKILL.md)     | MV3 extensions: service worker, message passing, content scripts, permissions |


### Frontend & UI


| Skill                                               | One-liner                                                                   |
| --------------------------------------------------- | --------------------------------------------------------------------------- |
| [react-client-expert](react-client-expert/SKILL.md) | Senior React client patterns: minimal state, Suspense + Query, XState, a11y |
| [semantic-markup-css](semantic-markup-css/SKILL.md) | Semantics, ARIA, contrast, native elements + Tailwind where CSS wins        |


### X / social data & profile safety


| Skill                                           | One-liner                                                                     |
| ----------------------------------------------- | ----------------------------------------------------------------------------- |
| [x-agent-resources](x-agent-resources/SKILL.md) | Official X Developer Platform primitives (llms.txt, skill.md, MCP, xurl)      |
| [cv-promote-guard](cv-promote-guard/SKILL.md)   | Sidecar-first, auditable guards for CV read/promote to external profile repos |


### Maintenance, security & supply chain


| Skill                                                       | One-liner                                                 |
| ----------------------------------------------------------- | --------------------------------------------------------- |
| [fix-dependency-security](fix-dependency-security/SKILL.md) | Fix vulns/deprecations with safe upgrade patterns         |
| [upgrade-packages](upgrade-packages/SKILL.md)               | Safe major/minor/patch upgrades with codemods             |
| [audit-allow-builds](audit-allow-builds/SKILL.md)           | Audit `allowBuilds` / lifecycle scripts in pnpm lockfile  |
| [audit-ide-dependencies](audit-ide-dependencies/SKILL.md)   | Audit Cursor/VS Code extensions and bundled deps          |


### Strategy & authoring


| Skill                                                   | One-liner                                            |
| ------------------------------------------------------- | ---------------------------------------------------- |
| [master-planner](master-planner/SKILL.md)               | Master plan = friction-removing automation web; scan library, pull pack, Orwell-tweak overlays, ontology for complex repos |
| [bdd-strategizer](bdd-strategizer/SKILL.md)             | Core-first BDD/TDD decomposition for large refactors |
| [author-workflow-skill](author-workflow-skill/SKILL.md) | Author new well-formed `SKILL.md` files              |
| [ste-orwell-writing](ste-orwell-writing/SKILL.md) | Write skill steps in Simplified Technical English and the reason in plain English |
| [semantic-name](semantic-name/SKILL.md) | Name the thing for its job in this context; Gate is not a default label |
| [dual-copy-skill-publish](dual-copy-skill-publish/SKILL.md) | Sync skill trees between project and portable library (or symlink) |
| [skill-rename-propagation](skill-rename-propagation/SKILL.md) | One-pass rename across folder, rules, packs, indexes, consumers |
| [higher-order-decision-architect](higher-order-decision-architect/SKILL.md) | First-principles decision framework before material architecture/API/security choices |
| [stellar-spacemap](stellar-spacemap/SKILL.md) | Evidence-driven architecture backlog docs: scorecards, SN-* blueprint cards, gantt order (was `stellar-roadmap`) |
| [odysseus-navigator](odysseus-navigator/SKILL.md) | Engineering judgment overlay: Odysseus mistakes ↔ CG/EVA hooks; slash plugin in [p10ns11y/plugins](https://github.com/p10ns11y/plugins/tree/main/odysseus-navigator); copy-paste system prompt in English ref |


### Shell workflow & verification


| Skill                                                       | One-liner                                                                                          |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [verification-cockpit](verification-cockpit/SKILL.md)       | Generate per-project `.agents/verification/` tmux cockpits for `av`-style verify workflows       |
| [shell-kernel-ontology](shell-kernel-ontology/SKILL.md)       | Route edits across shellyxz kernel ontology subgraphs (PATH, boundary, verify bridge, drift gate) |
| [session-unit-order](session-unit-order/SKILL.md)             | UWSM / graphical-session unit-order guard (project-born; dual-copy from arch-machine) |


### Durable product surfaces

Load [peram_senior_mlai_engineer](peram_senior_mlai_engineer/SKILL.md) plus **one** profile. SI is the system workflow that owns the write. The model may draft. Bodies are installed from the `si` plugin; these directories symlink to that plugin.


| Skill                                                       | One-liner                                                                                          |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [peram_senior_mlai_engineer](peram_senior_mlai_engineer/SKILL.md) | Spine: first principles, Machine First, presentation layer, profile router                    |
| [peram_data_workflows](peram_data_workflows/SKILL.md)       | Contract, gate, lineage, and replay for data that outlives the model                              |
| [peram_si_native_workflows](peram_si_native_workflows/SKILL.md) | Intent, draft, review, commit — SI-native elements as a screen workflow                       |
| [peram_si_service_harness](peram_si_service_harness/SKILL.md) | Admit, versioned route, eval, fallback, trace — the harness is the SI service                 |
| [peram_deterministic_saas](peram_deterministic_saas/SKILL.md) | Invariant, state machine, idempotent write, audit for classical SaaS                          |
| [peram_infra](peram_infra/SKILL.md)                         | One service the product needs; cost named; security scales; complexity stays with the product |
| [peram_devex](peram_devex/SKILL.md)                         | Reproduce, verify, review, ship — the fast path stays the secure path                         |


### Specialized


| Skill                                                           | One-liner                                              |
| --------------------------------------------------------------- | ------------------------------------------------------ |
| [cursor-transcript-harvest](cursor-transcript-harvest/SKILL.md) | Harvest Cursor sessions for prompt tuning / eval data  |
| [explore-repo-readonly](explore-repo-readonly/SKILL.md)         | Safe pre-change exploration of complex codebases       |
| [mvu-refactor-plan](mvu-refactor-plan/SKILL.md)                 | CMake + elomaxz MVU refactor planning and execution    |
| [src-tree-reorganize](src-tree-reorganize/SKILL.md)             | Move scattered sources under `src/` with build updates |


---

## Where these were forged

These skills weren't designed in a vacuum. They were **extracted from real projects after the fighting stopped** — [devprofile](https://github.com/p10ns11y/devprofile), [collab-finder](https://github.com/p10ns11y/collab-finder), [premflow](https://github.com/thecuriousts/premflow), [sorkalam-extension](https://github.com/p10ns11y/sorkalam-extension), and the harvest pipeline in [agent-prompt-tuning-lab](https://github.com/p10ns11y/agent-prompt-tuning-lab) — each with its own stack, its own failures, its own fixes that held up under pressure.

Project names and repo-specific paths live in [examples/README.md](examples/README.md), not in skill bodies. You get the portable lesson; the war stories stay in the footnotes.


| Project           | Stack                                                              | Primary skills                                                      |
| ----------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------- |
| [**devprofile**](https://github.com/p10ns11y/devprofile)    | Next.js 16, Biome, Tailwind v4, host-browser E2E, CV/PDF, X post search picker, xAI API, xAI collections (embedded datasets) | Context, fusion, frontend, devcontainer, supply chain               |
| [**collab-finder**](https://github.com/p10ns11y/collab-finder) | Tauri 2, Rust reactor, React, X API + LLM, MCP, SQLite             | Finder reactor, Tauri agentic, X resources, CV guard, git worktrees |
| [**premflow**](https://github.com/thecuriousts/premflow)      | C, CMake, elomaxz MVU                                              | MVU refactor, readonly explore, src reorganize                      |
| [**sorkalam-extension**](https://github.com/p10ns11y/sorkalam-extension) | MV3 Chrome extension, vanilla JS, Wiktionary + Tamil VU glossary   | chrome-extension-mv3                                                |
| [**thepulimaangani**](https://github.com/p10ns11y/thepulimaangani) | Tamil prosody, WASM parser, metre prediction | higher-order-decision-architect |
| [**arch-machine**](https://github.com/p10ns11y/arch-machine) | Arch bootstrap, archy Eagle/TEA, evidence, groxy/keeper | master-planner (`arch-guardian`), eagle (in-repo), fusion, stellar, verification |
| [**agent-prompt-tuning-lab**](https://github.com/p10ns11y/agent-prompt-tuning-lab) | Local Cursor transcript harvest → normalize → split → distill rules/skills | cursor-transcript-harvest, author-workflow-skill |


Copy overlays from [examples/overlays/](examples/overlays/) when adapting skills to a similar stack.

---

## Using skills in your project

1. **Symlink** the skills you need (global or `.cursor/skills/`).
2. **Declare** active skills in `AGENTS.md` with verification commands (`pnpm type-check`, `pnpm lint`, etc.).
3. **Optional:** Add a Cursor rule (`.cursor/rules/*.mdc`) to always apply context skills on large repos.
4. **Optional:** Copy a project overlay from [examples/](examples/README.md) into `.agents/skills/<skill>/references/`.

### Skill anatomy

```
my-skill/
├── SKILL.md          # Required — frontmatter + procedure (skill writing style in AGENTS.md)
├── references/       # English expansion / templates — load only if formal insufficient
├── scripts/          # Optional utilities agents can run
└── templates/        # Optional briefs, configs
```

Descriptions must be **third-person**, **specific**, and include **trigger terms** — agents route on `description`, not the title.

**Procedure text:** STE steps and a plain-English `Why:` line ([skill writing style](AGENTS.md#skill-writing-style)). Start from [author-workflow-skill/templates/SKILL.md](author-workflow-skill/templates/SKILL.md). A formal header may stay when a symbol carries a rule a sentence cannot. Put long English in `references/` and expand only if the skill body is not enough ([QUALITY.md](QUALITY.md)).

Author new skills with [author-workflow-skill](author-workflow-skill/SKILL.md).

**Credit:** the step shape in [ste-orwell-writing](ste-orwell-writing/SKILL.md) is ASD-STE100 Simplified Technical English. The plain-English reason follows George Orwell: short words, active voice, and no extra word. Skill bodies state the rules and do not name the authors.

### Portable workflows (Grok `.rhai`)

Grok Build runs **background workflows** as Rhai scripts. They are **not** skills and **not** installed by `grok plugin install`.

| | |
|--|--|
| **Discovery** | project `<repo>/.grok/workflows/*.rhai` · user `~/.grok/workflows/*.rhai` |
| **Launch** | `/workflow <meta.name> {…args}` · live runs: `/workflows` |
| **Disable** | `[workflows] enabled = false` or `GROK_WORKFLOWS=0` |
| **vs skill** | skill = procedure text; workflow = host-scheduled `agent()` phases |
| **vs plugin** | plugin may *ship* a `.rhai` under `plugin/.grok/workflows/` — you still **copy/symlink** into a discovery root |
| **odysseus plugin** | [p10ns11y/plugins odysseus-navigator](https://github.com/p10ns11y/plugins/tree/main/odysseus-navigator) — slash only (`/odysseus-core`, `/odysseus`); skill SoT stays in this library; **no** Rhai |

| Workflow | Chain | For |
|----------|-------|-----|
| [eva-emptiness](workflows/eva-emptiness.md) | eva-emptiness → control-graph | Blank sheet / epistemic emptiness (background) |
| [multi-agent-delivery](workflows/multi-agent-delivery.md) | orchestrator → control-graph → worktrees → split-to-prs | Multi-worker delivery |
| [dependency-harden](workflows/dependency-harden.md) | fix-deps → supply-chain → upgrades → allowBuilds | Node supply chain |
| [context-ignite](workflows/context-ignite.md) | ai-optimization → architecture-synthesis → optional stellar | Large-repo context |

```bash
cp workflows/*.rhai ~/.grok/workflows/
# or project: .grok/workflows/
# eva SoT also ships in https://github.com/p10ns11y/plugins (eva-emptiness/.grok/workflows/)
```

#### Scenario cheat-sheet (skill vs `/eva` vs workflow)

| Situation | Reach for |
|-----------|-----------|
| Obvious ≤2-file fix | no EVA — just fix + verify |
| Blank sheet, you want plan/Q&A approve | Grok `/eva` · Cursor `/eva` |
| Architecture/plan smells like hubris, fashion rewrite, big-bang, or missing VERIFY | [odysseus-navigator](odysseus-navigator/SKILL.md) · Grok `/odysseus-core` or `/odysseus` from [p10ns11y/plugins](https://github.com/p10ns11y/plugins/tree/main/odysseus-navigator) |
| Same emptiness ritual in background | Grok `/workflow eva-emptiness` · Cursor `/eva-workflow` (Rhai is Grok-only) |
| Act done, need parallel workers + PRs | `/workflow multi-agent-delivery` |
| Cold huge repo before any Probe | `/workflow context-ignite` |
| External claims need sources | `/deep-research …` (built-in) |
| Capture a thought mid-coding | premflow `/note` (plugin) |

Session-distilled drafts with broken skill chains live under [archive/distill/workflows/](archive/distill/README.md).

### Optional Cursor rules (`rules/`)

Some skills ship a thin **`.mdc` router** in [`rules/`](rules/) for `alwaysApply: true` behavior — e.g. [higher-order-decision-architect.mdc](rules/higher-order-decision-architect.mdc) loads the full skill on material decisions without duplicating the framework in every project. Symlink into `.cursor/rules/` alongside skills.

| Rule | alwaysApply | Job |
|------|-------------|-----|
| [clt-dual-load.mdc](rules/clt-dual-load.mdc) | **true** | Pre-filter: minimize extraneous for human∧agent, preserve germane, asymmetric agent parallel (A8) |
| [higher-order-decision-architect.mdc](rules/higher-order-decision-architect.mdc) | **true** | Material decision sequence router |
| [control-graph.mdc](rules/control-graph.mdc) | false | Discover/load control-graph on multi-step / thrash risk |
| [eva-emptiness.mdc](rules/eva-emptiness.mdc) | false | Discover/load EVA blank-sheet harness (Cursor: pair with `/eva` · `/eva-workflow`) |
| [odysseus-navigator.mdc](rules/odysseus-navigator.mdc) | false | Discover/load Odysseus judgment overlay on architecture/plan/hubris (compose with CG + EVA) |
| [master-planner.mdc](rules/master-planner.mdc) | false | Discover/load master-planner on pack/plan work |

---

## Contributing

If you've lost a battle worth documenting, contribute the win:

1. Keep `SKILL.md` under ~200 lines (hard ceiling ~500); put depth in `references/` or `examples/`. Write procedure steps in the [skill writing style](AGENTS.md#skill-writing-style).
2. **No project-specific paths in skill bodies** — use [examples/](examples/README.md) for overlays and provenance.
3. Prefer linking between skills over duplicating guardrails.
4. Include concrete verification steps and anti-patterns — especially the ones that cost you a day.
5. Workflows must chain **existing** skills only; no ghost `skill_chain` names.
6. Meet [QUALITY.md](QUALITY.md) CEE bar: Correctness, Effectiveness, Efficiency.

---

## License

[MIT](LICENSE) — use, copy, modify, and ship these skills however you want. Keep the copyright notice if you redistribute the files.

If a skill saves you a battle, a post on [X (@peramanathan)](https://x.com/peramanathan) helps others find it. No obligation — just good karma if you're inclined.

**You don't need to lose the same battles we did.**
