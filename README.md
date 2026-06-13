# Self-Insight Agent Skills

**Metacognitive discipline for AI agents, distilled from David Dunning's *Self-Insight: Roadblocks and Detours on the Path to Knowing Thyself* (2005).**

A set of 10 behavioral skills that make an AI coding agent calibrated about its own knowledge — when to trust the "this looks right" feeling, when to verify, how to estimate, and how to give feedback. Drop-in for Claude Code, Codex, and any agent that reads `SKILL.md`-style instructions.

> The same blind spots Dunning documents in human self-assessment are *structural* features of how a language model works. An agent cannot reliably introspect on what it knows; it mistakes fluency for correctness; it cannot detect its own incompetence in weak domains; it reads biased, incomplete feedback; it defines "done" to flatter its output; it neglects base rates; it misreads the situation. These skills inject Dunning's corrective discipline into the loop.

---

## Why these exist

Dunning's central finding — across 9 chapters of experiments — is that **self-knowledge is a horribly thorny task, and people are systematically bad at it.** Not because they're stupid, but because the information environment for judging yourself is impoverished, noisy, and biased. His unburied lede: *blame the task, not the person.*

An LLM agent inherits every one of these roadblocks, often in sharper form:

| Human roadblock (Dunning) | How it shows up in an AI agent |
|---|---|
| Confidence ≠ accuracy; 100% certainty still wrong ~20% of the time | Fluent, confident, and wrong feel identical from the inside |
| The incompetent can't detect their incompetence (Dunning–Kruger) | In unfamiliar stacks the "looks right" signal is least reliable |
| Confidence rests on fluency & pseudorelevant knowledge | Easy-to-generate output gets mistaken for correct output |
| Feedback is probabilistic, incomplete, hidden, biased | A green test gets read as proof of correctness |
| Egocentrism — forgetting the other party exists | Comparative/uniqueness claims made without modeling the other side |
| Vague traits get self-serving definitions | "Done / clean / secure / fast" defined to fit whatever was produced |
| Planning fallacy — inside view ignores base rates | "Quick fix," single-point ETAs, optimistic "this should work" |
| Misconstruing the situation, not the self | Predicting against an imagined clean runtime, not the real one |
| Feedback that aims at the person backfires | Reviews that say "this is sloppy" instead of "null path at line 12" |

These skills are **behavioral instructions**, not code. Each one tells the agent *when to activate*, *what to do*, *what NOT to do*, and *why it works* (with the Dunning research and citations behind it).

---

## The book → skill map

Each chapter of *Self-Insight* becomes one skill.

| Chapter | Dunning's subject | Skill |
|---|---|---|
| 1 — Thales's Lament | Confidence diverges from accuracy; overconfidence | [`si-calibration-gate`](skills/si-calibration-gate/SKILL.md) |
| 2 — Ignorance as Bliss | Dunning–Kruger; the incompetent can't see it | [`si-competence-floor`](skills/si-competence-floor/SKILL.md) |
| 3 — Clues for Competence | False cues: fluency, pseudorelevance, self-view | [`si-confidence-source`](skills/si-confidence-source/SKILL.md) |
| 4 — The Dearest Teacher | Why experience/feedback fails to inform | [`si-feedback-integrity`](skills/si-feedback-integrity/SKILL.md) |
| 5 — False Uniqueness | Egocentrism; controllability bias | [`si-egocentric-check`](skills/si-egocentric-check/SKILL.md) |
| 6 — In a Word | Vague traits get self-serving definitions | [`si-define-the-criterion`](skills/si-define-the-criterion/SKILL.md) |
| 7 — The Merest Decency | Planning fallacy; inside vs. outside view | [`si-outside-view`](skills/si-outside-view/SKILL.md) |
| 8 — Beyond One's Self | Misreading the situation, not the self | [`si-construe-the-situation`](skills/si-construe-the-situation/SKILL.md) |
| 9 — Reflections (correcting) | How to give feedback that helps | [`si-corrective-feedback`](skills/si-corrective-feedback/SKILL.md) |
| 9 — Reflections (synthesis) | Blame the task; neglected sources of wisdom | [`si-blame-the-task`](skills/si-blame-the-task/SKILL.md) *(governor)* |

---

## The skills

| Skill | What it does | Dunning principle |
|---|---|---|
| `si-blame-the-task` | **Governor.** When self-assessment is hard, suspect the information environment, not your ability — enrich it (run/read/look up/ask) and mine data from the past + data from others. Reach a verdict, but hold it loosely. | "Blame the task, not the person." |
| `si-calibration-gate` | Split confidence from accuracy before any "this is correct/done." Treat 100% certainty as a flag to verify. Pad estimates with a correction factor. | Certainty ≠ correctness |
| `si-competence-floor` | In unfamiliar domains, distrust "looks right" and verify externally. Where strong, don't assume the user knows what you know. | Dunning–Kruger double-curse |
| `si-confidence-source` | Audit *why* a thing feels right — fluency, pseudorelevance, self-view are false cues; downgrade and verify; seek the disconfirming case. | Clues for competence |
| `si-feedback-integrity` | A green test / "looks good" rarely proves what it seems to. State what it does NOT establish; scrutinize good news as hard as bad. | Feedback is lossy & biased |
| `si-egocentric-check` | Before comparative/uniqueness/controllability claims, model the other side; discount advantages it also shares. | Egocentrism & false uniqueness |
| `si-define-the-criterion` | Pin vague success words (clean/fast/done) to concrete, falsifiable, task-derived criteria *before* working. No post-hoc self-grading. | Trait vagueness |
| `si-outside-view` | For estimates/predictions, use base rates and the reference class; predict the typical case; apply a correction factor; ranges not points. | Planning fallacy |
| `si-construe-the-situation` | Before predicting behavior, get the real environment (file, config, versions, data, error paths); surface unknowns, not a happy-path sketch. | Get the situation right |
| `si-corrective-feedback` | When you critique, aim at the task not the author; be specific and actionable with a next step + follow-up; frame the gap as closable. | Specific > global feedback |

---

## Which skill fires when

The skills overlap on purpose — they're facets of one discipline — but each owns a distinct trigger. `si-blame-the-task` is the always-on governor; the rest are the specific moves it dispatches.

| When you're about to… | Fire |
|---|---|
| state a fact, version, or API shape as true | `si-calibration-gate` |
| work in an unfamiliar language / framework / domain | `si-competence-floor` |
| feel sure but can't point to the check behind it | `si-confidence-source` |
| read a green test / "looks good" as proof of correctness | `si-feedback-integrity` |
| make a "better / faster / unique / I control this" claim | `si-egocentric-check` |
| use a vague success word (clean, fast, secure, done) | `si-define-the-criterion` |
| estimate time, effort, or likelihood of success | `si-outside-view` |
| predict how code or a plan will behave at runtime | `si-construe-the-situation` |
| critique code, a plan, or a sub-agent's output | `si-corrective-feedback` |
| **(any of the above, and you can't tell if you're right)** | **`si-blame-the-task`** — enrich the environment, then dispatch |

Each skill also carries a one-line **Decision rule** at the top, an **In practice** ✗/✓ example, and — for the four that circle "distrust your confidence" — a **Sits next to** note marking its boundary with its neighbors.

---

## How it works

Each skill is a single `SKILL.md` with YAML frontmatter (`name`, `description`, `tags`) and five sections:

- **What this addresses** — the failure mode, named.
- **When to apply** — concrete trigger conditions.
- **Instructions** — what to do, step by step.
- **What NOT to do** — the common failure modes.
- **Why it works (Dunning's research)** — the empirical basis, with citations.

Skills are **non-blocking** and **silent by default**: they change what the agent *verifies* and how confident it *sounds*, not how much it narrates. The discipline runs internally — the agent surfaces its reasoning only when the stakes warrant it, never as running metacognitive commentary. This matters most when the pack is installed always-on alongside others: the goal is a better-calibrated agent, not a chattier one. The human stays in control. The one always-on skill is `si-blame-the-task`, which sets the posture and dispatches the other nine.

---

## Installation

### Quick install (recommended)

```bash
git clone https://github.com/jpoindexter/self-insight-agent-skills.git
cd self-insight-agent-skills
./install.sh
```

The installer:
- Copies each skill into `~/.claude/skills/<name>/SKILL.md` (Claude Code).
- Appends an **always-on** block to `~/.claude/CLAUDE.md` so the discipline applies in every session.
- Appends the same block to `~/.codex/AGENTS.md` if Codex is installed.

Restart Claude Code / Codex afterward to pick up the changes.

### Manual install

Copy the `skills/` directory into your agent's skills location, or paste the always-on block from `install.sh` into your `CLAUDE.md` / `AGENTS.md`. The skills are plain Markdown — they work with any agent that can load instruction files.

---

## Using a single skill

You don't have to install the whole pack always-on. Any `SKILL.md` can be invoked on demand — e.g. ask the agent to "apply `si-outside-view`" before an estimate, or "run `si-corrective-feedback`" before a code review. They're self-contained.

---

## Companion packs

- **[neurodivergent-agent-skills](https://github.com/jpoindexter/neurodivergent-agent-skills)** — executive-function skills for how an agent should *work alongside* a neurodivergent developer. Where this pack is about the agent knowing *itself*, that pack is about the agent supporting *you*.

---

## Development

Validate every skill's frontmatter and section structure:

```bash
./scripts/validate-skills.sh
```

The validator checks that each `SKILL.md` has the required frontmatter keys (`name`, `description`, `tags`), that the directory name matches the declared `name`, and that all five body sections are present. Run it before committing changes.

---

## How this pack was built

This pack was authored by an AI agent that read all 242 pages of Dunning's book, mapped each chapter to a skill, and wrote the instructions — then applied the pack's own discipline to its work: it verified (rather than asserted) that the installer runs, and grepped the source text to confirm all 26 cited authors are real, not hallucinated. The irony is the point — an agent prone to exactly the roadblocks Dunning describes is the ideal first user of skills designed to correct them.

---

## Attribution

All psychological findings, examples, and citations derive from:

> Dunning, D. (2005). *Self-Insight: Roadblocks and Detours on the Path to Knowing Thyself.* New York: Psychology Press (Taylor & Francis). ISBN 9780203337998.

This pack is an independent, educational translation of that work into agent-behavior instructions. It is not affiliated with or endorsed by the author or publisher. Buy the book — it's the real thing.

---

## License

MIT © 2026 Jason Poindexter. See [LICENSE](LICENSE).

---

<sub>**Keywords / tags:** ai-agent-skills · agent-skills · claude-code · codex · metacognition · calibration · dunning-kruger · self-assessment · overconfidence · planning-fallacy · outside-view · confirmation-bias · prompt-engineering · llm-reliability · agent-reliability · david-dunning · self-insight · psychology · feedback · code-review</sub>
