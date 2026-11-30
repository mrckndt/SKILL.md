---
title: Portable Intent Review Engine - Plan
type: feat
date: 2026-11-26
topic: portable-intent-review-engine
artifact_contract: ce-unified-plan/v1
product_contract_source: ce-brainstorm
execution: code
---

# Portable Intent Review Engine - Plan

## Goal Capsule

- **Objective:** Enable a developer to run `intent-review` in any Agent Skills-compatible coding agent and receive high-precision, systems-level critique of intent drift, operational footprint, security, test integrity, and defects without vendor-locked commands or low-level code narration.
- **Means:** Upgrade `skills/intent-review/` in place with a portable Hunt-Then-Kill specialist hunter, Cold-Start Adversarial Disprover, High-risk Cross-Model Critic, systems-minded Reader Profile, and non-empty System Footprint scan (KTD1, KTD2, KTD5, KTD7, KTD10).
- **Product authority:** Confirmed in interactive `ce-brainstorm` and `ce-plan` dialogue; Product Contract `R1`–`R22` governs behavior, Planning Contract `KTD1`–`KTD10` governs mechanism within those bounds, and active scope is confined to `skills/intent-review/` and its entry in `README.md`.
- **Product Contract preservation:** changed: `R22` and removed session-only meta-constraint entries — clarified `R22` frontmatter validation alongside `README.md` host-extension keys (`argument-hint`, `disable-model-invocation`) and removed session-only process text per user instruction.
- **Stop conditions:** Stop and surface a blocker if upstream `skills-ref` rejects spec-standard fields (`name`, `description`, `metadata`) after stripping the two documented host-extension keys, or if any change would violate the read-only target-repo guarantee in `R13`.
- **Execution profile:** Dependency-ordered unit implementation (`U1` followed by parallelizable `U2` and `U3`, then `U4` and `U5`, then `U6`) verified by ephemeral stripped-copy `skills-ref validate`, `rg` leakage and header gates, and scenario walkthroughs, finished by the interactive implementer or `ce-work`.

---

## Product Contract

### Summary

`intent-review` will replace all Cursor and Claude Code built-in reviewers in place with a portable Hunt-Then-Kill review engine across subagent-capable coding agents, falling back to sequential passes on single-agent hosts. Risk-scaled specialist hunters, user-approved existing project checks, a Cold-Start Adversarial Disprover, and a High-risk Cross-Model Critic pair with a systems-minded Reader Profile that bans function-call narration, adds a compact non-empty System Footprint scan, and replaces the `Engineer details` dump with on-demand drill-down while keeping exact code symbols in trailing reference tags and the coding-agent fix prompt. Pre-diff Intent, Blind Backtranslation, Drift scoring, and `.intent-review/` plan contracts from Maddila et al., 2026 remain intact.

### Problem Frame

`skills/intent-review/` implements the Forest-and-Trees critique model from Maddila et al., 2026, pairing pre-diff Intent extraction and Blind Backtranslation with defect and test-integrity review. While its Forest design and base-revision rule authority are portable, its Trees layer in `skills/intent-review/SKILL.md` and `skills/intent-review/references/review.md` is tightly bound to Claude Code commands such as `/code-review` and `/security-review` and to Cursor `bugbot` and `security-review` subagents, alongside host-specific plan directories and model-routing rules. Any other Agent Skills host—such as OpenCode, Codex CLI, Gemini CLI, or custom SDK agents—cannot run `intent-review` as designed.

Even inside Claude Code and Cursor, those vendor built-ins frequently degrade or underperform. Local `/code-review` in Claude Code runs as a single forked prompt that ignores `REVIEW.md`, while `/security-review` requires an `origin/HEAD` ref and only diffs the current branch. Cursor's `security-review` requires Cloud Agents and MCP setup, and both Cursor built-ins reject commit ranges, path subsets, non-default bases, and diff-only PR reviews—silently dropping `Pass A` to a 15-line fallback prompt. Meanwhile, `Pass C` overloads eight distinct review tasks into one subagent, and `Step 4` runs the five-criterion Spotlight critic inside the main orchestrator context rather than an isolated falsifier, exposing candidate filtering to anchoring and false consensus.

Finally, `skills/intent-review/SKILL.md` currently frames its reader around "algorithms, data structures" while requiring symbol-level citations throughout output sections and appending an `Engineer details` block at the end of reviews. In practice, that framing nudges models into narrating low-level function-call chains and code mechanics rather than surfacing the system-level changes—new outgoing network calls, database schema or write-volume shifts, new dependencies, hidden state, duplicated code paths, unhandled or swallowed errors, and scaling traps—that a systems-minded reader actually needs to judge a change quickly and drill into on demand.

### Key Decisions

- **Evolve `intent-review` in place:** Upgrade `skills/intent-review/` directly rather than publishing a separate standalone code-review skill `(session-settled: user-approved — chosen over a standalone review skill woven into intent-review: the author has no standalone non-intent review workflow, and one self-contained skill avoids cross-skill subagent path fragility and conflicting reader profiles)`. Governs R1, R22.
- **Remove vendor built-in reviewers completely:** Delete all Claude Code and Cursor built-in review invocations rather than keeping a `--builtin` flag or built-in-first path `(session-settled: user-directed — chosen over an opt-in --builtin flag and built-in-first fallback: guarantees identical review coverage across every coding agent and eliminates host-specific failure branches)`. Governs R1, R2.
- **Subagent-first execution with sequential single-agent fallback:** Target subagent-capable CLI and IDE agents as the primary path while supporting single-agent hosts sequentially `(session-settled: user-directed — chosen over requiring subagents or optimizing solely for single-context chat: preserves true context isolation where available without breaking portability on simpler hosts)`. Governs R3, R4.
- **Hunt-Then-Kill engine with High-risk Cross-Model Critic:** Pair parallel specialist hunters and a one-way Cold-Start Adversarial Disprover with a capability-gated Cross-Model Critic on High-risk reviews `(session-settled: user-directed — chosen over session-model-only Hunt-Then-Kill, multi-turn Reviewer-Critic rebuttal loops, and Invariant-First counterexample auditing: captures aggressive hunting, context-asymmetric falsification, and cross-family blind-spot detection at predictable runtime)`. Governs R7, R8, R9, R10, R11, R15, R16, R17.
- **Read-only workspace with pre-verdict existing checks only:** Move optional user-approved project test, lint, and type-check runs ahead of candidate falsification while forbidding generated reproduction scripts `(session-settled: user-directed — chosen over post-verdict-only checks and ephemeral /tmp reproduction probes: lets real check output confirm or refute candidates while avoiding runtime side effects, untrusted diff execution, and import-debugging loops)`. Governs R13, R14, R15.
- **Systems-minded Reader Profile, System Footprint scan, and on-demand drill-down:** Reframe the Reader Profile around system boundaries and operational behavior, add a non-empty System Footprint scan, and replace `Engineer details` with on-demand follow-up depth `(session-settled: user-directed — chosen over retaining the Engineer details footer or reporting system signals only when broken: surfaces operational and architectural shifts clearly without low-level function-call soup)`. Governs R8, R9, R12, R18, R19, R20, R21.
- **Apply systems-minded prose rules across all three modes:** Enforce the updated Reader Profile and ban on unsolicited function-call narration and code dumps across `plan`, `review`, and `explain` playbooks. Governs R18, R19.
- **User-confirmed alternate model routing on High risk:** Prompt the user before routing the High-risk Cross-Model Critic to another model family so token cost remains predictable. Governs R17.
- **Keep scope inside the `intent-review` skill package:** Exclude host-specific wrapper files outside `skills/intent-review/` for this iteration unless requested later. Governs R1.

### Actors

- A1. **Developer** — invokes `intent-review`, confirms external plan reads, existing check execution, and alternate model selection, acts on the review verdict, and requests deeper drill-downs when desired.
- A2. **Orchestrator** — resolves git or PR scope, builds pre-diff Intent, dispatches isolated passes or sequential fallback, scores Drift, compiles the non-empty System Footprint scan, and renders the systems-minded output.
- A3. **Blind Backtranslator** — translates the raw diff into a neutral Task List and Change Structure prose with zero access to intent, commit messages, PR descriptions, or contracts.
- A4. **Specialist Hunters** — read-only passes covering Correctness and Scaling, Integrity and History, and conditional 3-Phase Security that aggressively investigate changed paths, surrounding callers, and system-footprint shifts.
- A5. **Cold-Start Adversarial Disprover** — fresh-context verifier that receives bare candidate claims, locations, pre-diff goals and out-of-scope bounds, base-revision rules, and check outputs, attempting to refute candidates with code evidence.
- A6. **Cross-Model Critic** — optional fresh-context verifier on a different model family that audits surviving `Critical` and `High` findings on `High` Risk Tier reviews.

### Requirements

**Portability and Host Independence**

- R1. `intent-review` operates as a self-contained Agent Skill inside `skills/intent-review/` with no invocations or references to Claude Code or Cursor built-in review commands.
- R2. Change Review executes the same portable review and verification pipeline across all five target types: uncommitted working-tree changes, branch ahead of base, pull request, commit range, and path subset.
- R3. On hosts that expose subagent spawning, `intent-review` dispatches each hunter, backtranslator, and critic in a fresh context using capability-based instructions rather than host-specific tool names.
- R4. On hosts without subagent spawning, `intent-review` runs each pass sequentially with explicit role-reset boundaries and records the single-session execution caveat in the Verdict notes.
- R5. Plan discovery checks explicit `--plan` paths, matching `.intent-review/*-contract.md` files, and repo-local plan directories such as `docs/plans/`, asking via the host's ask tool or plain chat before reading any path outside the repository root.
- R6. Effort scaling applies `high` reasoning effort on `High` Risk Tier or explicit `high` runs when the host exposes an effort control, falling back to deeper context budgets when effort controls are absent.

**Specialist Hunting Passes and System Footprint Signals**

- R7. Every Change Review that modifies source, configuration, test, or dependency files dispatches a Correctness and Scaling Hunter and an Integrity and History Hunter alongside Blind Backtranslation, scaling task depth to the Provisional Risk Tier.
- R8. The Correctness and Scaling Hunter uses repository search and file reads to trace callers, callees, state transitions, unhandled or swallowed errors, missing timeouts or unbounded concurrency, excessive file or database writes, and plain-text Big-O or query scaling across changed paths without reporting style or naming nits.
- R9. The Integrity and History Hunter checks caller blast radius to confirm or raise the Risk Tier, prior-commit invariants via `git log -L` or `git blame`, test and gate tampering including one-line bug falsifiability for new tests, removed guards, duplicated code paths or bypassed project helpers, hardcoded operational values, major behavior changes to existing flows, rollback or compatibility traps, dependency manifest consistency and typosquatting, doc accuracy, and out-of-scope edits.
- R10. When the Provisional or confirmed Risk Tier is `High`, security review is requested, or a `Medium` change touches security-sensitive paths, `intent-review` runs a 3-Phase Security Hunter covering repository security pattern discovery, comparative deviation analysis, and untrusted source-to-sink or privilege-boundary tracing.
- R11. The Security Hunter enforces explicit Hard Exclusions that drop theoretical denial-of-service, memory-safety claims in memory-safe languages, log spoofing, path-only SSRF, and test-only file findings unless concrete exploitability is demonstrated.
- R12. Specialist Hunters report structured System Footprint observations across external HTTP or API calls, database schema or write-volume changes, new dependencies or config and environment knobs, caches or background timers, duplicated code paths or bypassed helpers, major behavior shifts to existing features, unhandled or swallowed errors, and Big-O scaling.

**Verification, Read-Only Checks, and Cross-Model Critique**

- R13. `intent-review` keeps tracked files, the git index, commits, branches, and remotes untouched, writing only `.intent-review/` contracts and git's `info/exclude` while never executing generated reproduction scripts.
- R14. On `Medium` and `High` Risk Tiers when existing test, lint, or type-check commands are defined in the repository and the reviewed target matches the checked-out working tree, `intent-review` asks once for user approval to run those commands before candidate falsification so their exit status and output inform verification.
- R15. All hunter defect candidates pass through a Cold-Start Adversarial Disprover that receives bare candidate claims, code locations, the pre-diff Goal List and Out-of-Scope bounds, base-revision repository rules loaded via `git show <base>:<path>`, and approved check output, never the hunters' narratives.
- R16. The Cold-Start Adversarial Disprover attempts to refute each candidate by citing executable contradicting callers, guards, types, or sanitizers, retaining only code-grounded findings that satisfy all five Spotlight criteria: `Correct`, `Relevant`, `Consistent`, `Actionable`, and `Accepted`.
- R17. On `High` Risk Tier or `--ask-model` runs where the host offers a callable non-downgrade model from another provider family, `intent-review` asks the user once whether to run an independent Cross-Model Critic over surviving `Critical` and `High` findings, defaulting to the session model otherwise.

**Systems-Minded Reader Profile, Output Shape, and Critique Foundation**

- R18. `intent-review` defines a systems-minded technical Reader Profile across `plan`, `review`, and `explain` modes for readers who understand system architecture, network and storage I/O, state, permissions, configuration, and Big-O scaling without reading application code day-to-day.
- R19. User-facing prose across `plan`, `review`, and `explain` makes system components, data flows, boundaries, and runtime consequences the subjects of sentences rather than narrating function, class, or variable call chains or emitting unsolicited code quotes, confining exact `path/file.ext` and symbol names to trailing reference tags and the coding-agent fix prompt.
- R20. Change Review output includes a compact System Footprint section that renders only non-empty verified categories from `R12` in plain operational terms and prints a single explicit none-line when all eight categories are empty.
- R21. Change Review omits the `Engineer details` section by default and closes with a brief invitation to ask for deeper code or execution-trace detail on any item on demand.
- R22. `intent-review` preserves pre-diff Intent extraction, Blind Backtranslation, Drift scoring across `DNF` and `Harmful UC` categories, `.intent-review/` plan contracts, and Agent Skills specification conformance via `skills-ref validate` alongside the `README.md`-documented `argument-hint` and `disable-model-invocation` frontmatter extensions.

### Key Flows

```mermaid
flowchart TB
  S0[Scope & Provisional Risk Tier: file names and line counts only] --> S1[Pre-Diff Intent: Goal List without reading diff]
  S1 --> P_BT[Blind Backtranslator: diff only, no intent or commits]
  S1 --> P_CS[Correctness & Scaling Hunter: callers, errors, I/O, Big-O, footprint]
  S1 --> P_IH[Integrity & History Hunter: blast radius, blame, tests, duplication, footprint]
  S1 --> P_SEC[3-Phase Security Hunter: Medium-sec or High tier]
  P_IH -->|Tier raised to High| P_SEC
  P_CS --> CHK[Post-Hunt Gate: Optional Worktree Check Run + High-Tier Model Prompt]
  P_IH --> CHK
  P_SEC --> CHK
  CHK --> DISP[Cold-Start Adversarial Disprover: bare claims + goals + base rules + check output]
  DISP -->|High tier + approved alternate family| CMC[Cross-Model Critic: surviving Critical / High claims]
  DISP -->|Default / Medium / Low| SYN[Orchestrator: Drift + Verified System Footprint + Spotlight + On-Demand Offer]
  CMC --> SYN
  P_BT --> SYN
```

- F1. **Standard Multi-Subagent Change Review**
  - **Trigger:** Developer invokes `intent-review` on a local change, branch, range, path, or PR in a subagent-capable host.
  - **Actors:** A1, A2, A3, A4, A5, A6
  - **Steps:** A2 resolves scope from file names and line counts without reading diff hunks, extracts the pre-diff Goal List, and loads base-revision project rules. A2 dispatches A3 and the applicable A4 hunters in parallel; if A4's Integrity Hunter raises the Risk Tier, A2 runs any skipped hunter tasks and A4's 3-Phase Security Hunter. At one consolidated post-hunt gate, A2 asks A1 to approve existing project checks when worktree-aligned on `Medium`/`High` tier and to confirm alternate-family routing when `R17` applies. A2 deduplicates bare defect claims and dispatches A5 without hunter narratives; surviving `Critical` and `High` claims pass through A6 when approved. A2 reconciles System Footprint against A5 refutations, scores Drift, ranks verified Spotlight findings in systems-level prose with trailing location tags, emits the self-contained coding-agent fix prompt, and invites on-demand drill-down.
  - **Outcome:** Portable, high-signal Forest-and-Trees critique readable at the system level without low-level code dumps.
  - **Covers:** R1, R2, R3, R7, R8, R9, R10, R11, R12, R13, R14, R15, R16, R17, R18, R19, R20, R21, R22.

- F2. **Single-Agent Sequential Fallback**
  - **Trigger:** Developer invokes `intent-review` in an agent host that offers no subagent spawning tool.
  - **Actors:** A1, A2
  - **Steps:** A2 establishes pre-diff Intent before reading diff contents, then executes Blind Backtranslation, applicable Specialist Hunters, optional approved existing checks, and Cold-Start Disprover falsification sequentially using explicit role-reset boundaries and mandatory fresh caller/guard reads per candidate. A2 records in Verdict notes that passes shared a single session context.
  - **Outcome:** Full review completes portably on single-agent hosts with transparent context-isolation caveats.
  - **Covers:** R4, R7, R14, R15, R16, R20, R21, R22.

- F3. **Dynamic Risk-Tier Escalation**
  - **Trigger:** A change initially classified as `Low` or non-security `Medium` modifies a shared helper with wide caller fan-out or removes an authorization or validation guard discovered by the Integrity Hunter.
  - **Actors:** A1, A2, A4, A5, A6
  - **Steps:** A4's Integrity Hunter reports the confirmed `Medium` or `High` Risk Tier to A2. Before running the post-hunt gate and A5, A2 executes any `Low`-pruned hunter checks plus A4's 3-Phase Security Hunter when `High` or security-adjacent, then presents one consolidated check-and-model confirmation to A1.
  - **Outcome:** Full defect, history, and security coverage runs even when file paths alone understated the change's risk.
  - **Covers:** R7, R9, R10, R11, R14, R15, R17.

### Acceptance Examples

- AE1. **Commit-range review in a third-party agent**
  - **Covers:** R1, R2, R3, R7, R14.
  - **Given:** A developer runs `intent-review review HEAD~3..HEAD~1` inside OpenCode or Codex CLI on a TypeScript backend repository.
  - **When:** `intent-review` resolves the historical range and launches review passes.
  - **Then:** No Claude Code or Cursor built-in commands are attempted, Blind Backtranslation and Specialist Hunters inspect target files via `git show HEAD~1:<path>` rather than working-tree disk files, local check execution is skipped because `HEAD~1` is not the working tree, and Verdict notes why static verification only ran.

- AE2. **Cold-start falsification drops an anchored false positive**
  - **Covers:** R15, R16.
  - **Given:** The Correctness Hunter flags a suspected null-dereference with a persuasive explanation, while all callers pass inputs validated by upstream schema middleware.
  - **When:** The Orchestrator hands only the bare claim, location, and Goal List to the Cold-Start Adversarial Disprover.
  - **Then:** The Disprover inspects the executable caller middleware, cites the validation guard as `REFUTED_EVIDENCE`, and drops the finding before Spotlight ranking.

- AE3. **Pre-verdict approved check resolves a borderline candidate**
  - **Covers:** R13, R14, R15.
  - **Given:** A checked-out `Medium` tier branch edits a shared serializer, the base-revision manifest defines `npm test` and `npm run typecheck`, and a hunter flags a suspected return-type break on an optional field.
  - **When:** The developer approves running the existing check commands at the post-hunt gate.
  - **Then:** `intent-review` passes the real typecheck and test exit statuses and output into the Cold-Start Disprover without creating or running any ad-hoc reproduction script, and reports the exact commands and exit codes in Verdict.

- AE4. **Hard Exclusion filters theoretical security noise**
  - **Covers:** R10, R11, R16.
  - **Given:** A `High` tier diff modifies an internal Rust parser and adds a regex filter on a non-auth query parameter.
  - **When:** The 3-Phase Security Hunter and Cold-Start Disprover evaluate candidate security findings.
  - **Then:** Claims of Rust buffer overflow or theoretical regex DoS are excluded under Hard Exclusions, while any genuine source-to-sink injection or missing tenant check on the route survives to Spotlight.

- AE5. **Host without subagents completes with explicit Verdict note**
  - **Covers:** R4, R22.
  - **Given:** A developer invokes `intent-review` in a CLI agent with file and shell tools but no subagent tool.
  - **When:** Change Review runs from Intent through Verdict.
  - **Then:** All passes execute sequentially in-session, pre-diff Intent is written before diff hunks are read, and Verdict `Notes` states that passes ran in a single session context without fresh-subagent isolation.

- AE6. **System Footprint surfaces operational shifts without function-call soup**
  - **Covers:** R12, R18, R19, R20, R21.
  - **Given:** A feature diff adds a new outgoing webhook HTTP call without a timeout, adds a `last_synced_at` database column, swallows HTTP 500 responses inside a catch block, and touches no dependencies or caches.
  - **When:** `intent-review` emits the review output.
  - **Then:** System Footprint renders only the non-empty categories—external network call without timeout, new database column, and swallowed HTTP failure—in plain operational prose with trailing `path/file.ext` tags rather than function-call narration, omits empty dependency/cache lines and the `Engineer details` section, puts self-contained symbol instructions inside `Prompt for your coding agent`, and invites the user to drill into any item on demand.

### Success Criteria

- **Strict information-isolation boundaries:** Pre-diff Intent never reads diff hunks, Blind Backtranslation never reads intent sources or commit prose, and the Cold-Start Disprover never receives hunter justifications.
- **Systems-first readability:** A technical reader who does not read application code day-to-day can understand every finding, operational footprint shift, and risk on the first read without encountering function-call chains as prose subjects or walls of low-level detail.
- **High signal-to-noise Spotlight:** Style nits, generic best-practice advice, and excluded theoretical security claims are suppressed so Spotlight contains only verified, actionable issues or stays empty on clean diffs.

### Scope Boundaries

- Creating a separate standalone general-purpose code-review skill outside `skills/intent-review/`.
- Editing working-tree files via `--fix`, posting inline GitHub PR or GitLab MR comments via `--comment`, or running hosted CI bots.
- Generating or executing ad-hoc reproduction scripts, `/tmp` harnesses, or inline `-c` / `-e` probes per R13.
- Changing the Maddila et al., 2026 Forest pipeline (pre-diff Intent, Blind Backtranslation, Drift rubric) or `.intent-review/` contract format per R22.

#### Deferred to Follow-Up Work

- Optional host-specific slash-command wrapper files outside `skills/intent-review/`, such as `.opencode/commands/intent-review.md`.

### Dependencies / Assumptions

- Local `git` CLI is available for diff inspection, blame/history queries, and `git show <base>:<path>` rule loading; `gh` CLI is required only when targeting a GitHub pull request by number or URL.
- Base-revision repository rule files (`AGENTS.md`, `CLAUDE.md`, `REVIEW.md`, `CODING_STANDARDS.md`, `.cursor/BUGBOT.md`, `.cursor/rules/`) remain read as passive repository data via `git ls-tree` and `git show <base>:<path>` whenever present in a target repo, without coupling `intent-review` to any specific host runtime.
- `uvx` or a local `skills-ref` installation is available to run upstream `skills-ref validate` against a frontmatter-sanitized temporary copy of `skills/intent-review`.

### Sources / Research

- Existing skill implementation: `skills/intent-review/SKILL.md`, `skills/intent-review/references/review.md`, `skills/intent-review/references/plan.md`, `skills/intent-review/references/explain.md`, `skills/intent-review/references/paper.md`, `README.md`.
- Local vendor review documentation audited: `research/claude-code-review.md`, `research/claude-code-review-local.md`, `research/claude-security-guidance.md`, `research/claude-commands.md`, `research/cursor-agent-review.md`, `research/Security Review _ Cursor Docs.html`, `research/Customize Code Review - Claude Code Docs.html`.
- Agent Skills format specification, [agentskills.io/specification](https://agentskills.io/specification) — frontmatter field allowlist, `<500`-line `SKILL.md` budget, and one-level-deep reference constraint.
- Maddila et al., *From Code Review to Code Critique: Intent, Drift, and Spotlight for AI-Generated Diffs at Scale*, [arXiv:2607.29516v2](https://arxiv.org/abs/2607.29516v2), Aug 2026 — Forest vs. Trees critique, blind backtranslation, DNF/UC drift, and 5-criterion Spotlight critic.
- Qiu & Gill, *Adversarial Review: Structured Disagreement for Grounded Agentic Code Review*, [arXiv:2608.18167](https://arxiv.org/abs/2608.18167), Aug 2026 — false-consensus failure modes in naive reviewer–critic loops and `DISAGREE_EVIDENCE` rules in pure-text `SKILL.md` protocols.
- Agarwal, *Refute-or-Promote: Adversarial Stage-Gated Multi-Agent Review for High-Precision LLM-Assisted Defect Discovery*, [arXiv:2604.19049](https://arxiv.org/abs/2604.19049), Apr 2026 — claim-only context asymmetry, adversarial kill mandates, downward severity recalibration, and Cross-Model Critic.
- Cursor Engineering, *Building a better Bugbot*, [cursor.com/blog/building-bugbot](https://cursor.com/blog/building-bugbot), Jan 2026 — agentic tool-using exploration with aggressive hunter prompts paired with a separate false-positive validator.
- Anthropic, *claude-code-security-review*, [github.com/anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) — 3-phase security review covering repo pattern discovery, comparative deviation, and source-to-sink tracing alongside Hard Exclusions.
- OpenAI, *A Practical Approach to Verifying Code at Scale*, [openai.com/safety-alignment/scaling-code-verification](https://openai.com/safety-alignment/scaling-code-verification/), Dec 2025 — signal-over-noise utility optimization and repo-wide navigation plus check verification.

---

## Planning Contract

### Key Technical Decisions

- KTD1. **Preserve documented host frontmatter extensions with stripped-copy `skills-ref` validation:** Retain `argument-hint` and `disable-model-invocation: true` in `skills/intent-review/SKILL.md` per `README.md` while validating spec-owned fields by stripping only those two keys into a nested `<tmpdir>/intent-review/` copy before running `skills-ref validate` `(session-settled: user-directed — chosen over dropping argument-hint and disable-model-invocation for unmodified skills-ref runs: prevents unprompted model auto-invocation on casual review/explain mentions and preserves slash-command hints while still enforcing spec compliance)`. Advances R1, R22.
- KTD2. **One-hop reference layout with conditional `references/security.md`:** Keep `skills/intent-review/SKILL.md` under 120 lines, keep Change Review orchestration plus Backtranslator, Correctness, Integrity, Disprover, and Cross-Model Critic prompts in `skills/intent-review/references/review.md`, and isolate the 3-Phase Security Hunter plus Hard Exclusions in `skills/intent-review/references/security.md` linked directly in `SKILL.md` Step 1 for one-hop discovery while reading `<skill-dir>/references/security.md` only after Step 2 resolves Provisional `High` or `Medium-sec`, when security review is explicitly requested, or when `F3` escalates the tier. Advances R1, R7, R10, R11, R22; bake-off was skipped because the one-hop specification rule directly eliminated nested sub-reference designs.
- KTD3. **Orchestrator-interpolated prompts to shell-capable read-only subagents:** Resolve `<skill-dir>` inside the Orchestrator via `${CLAUDE_SKILL_DIR}` with fallback to the directory containing `SKILL.md`, which Core Operating Rule 2 explicitly permits when installed outside `<repo root>`. Pass fully interpolated prompts carrying `Allowed Inputs`, `Forbidden Inputs`, and untrusted-data fences to general subagents that retain file-read, search, and shell access for read-only `git` and `gh` queries under prompt-enforced read-only rules—never shell-disabled `explore` presets, falling back to `R4` sequential execution when subagents lack shell access. Advances R1, R3, R4, R15.
- KTD4. **Three explicit Target Inspection Modes across all five target types:** Propagate one of three `Inspection Mode` values (`worktree`, `revision-range`, `diff-only-pr`) paired with untracked-file and `-- <p>` path-subset scope modifiers to every pass and `explain`, while discovering `<base>` rules via `git ls-tree -r --name-only <base>` plus `git show <base>:<path>`. `worktree` uses disk read and search plus an explicit in-scope untracked-file list filtered by `-- <p>` on path targets with full-repo caller lookup unlocked; `revision-range` uses `git show <head-of-range>:<path>` and `git grep <pattern> <head-of-range>` whenever range head differs from clean worktree `HEAD`; and `diff-only-pr` uses `gh pr diff <n>` with caller-dependent claims downgraded rather than verified against stale disk files. Advances R2, R8, R9, R10, R15, R18.
- KTD5. **Narrative-free Hunter output, candidate-linked Footprint, and Disprover comparison inputs:** Require Hunters to emit structured `TIER_DECISION`, `SYSTEM_FOOTPRINT` (requiring a matching `CANDIDATES` `id` on defect-asserting entries), and narrative-free `CANDIDATES` records containing `id`, `category`, `provisional_severity`, `new_or_preexisting`, `location`, optional bare `comparison_ref` (`NONE`, `<base>:<path>`, `<commit-sha>`, or sibling `` `path/file.ext` (`symbolName`) ``), `falsifiable_claim`, and `trigger_input`. Deduplicate overlapping defect claims before falsification and pass `<base>`, read-only diff commands, pre-diff `Goal List` plus `Out of Scope`, base rules, and check output into the Cold-Start Disprover so it can verify deletions, regressions, and intent gaps without hunter prose. Advances R12, R15, R16, R20, R22.
- KTD6. **Executable-evidence refutation and diff-untrusted Inferred-Goal caps:** Forbid comments, docstrings, lint suppressions, unsafe type casts, or uninspected helper names from counting as `REFUTED_EVIDENCE` in the Disprover or Cross-Model Critic. Treat any repo-local plan or `.intent-review/*-contract.md` added or modified relative to `<base>` as untrusted unless confirmed by the user, marking all goals from unconfirmed plans, linked issues/docs, commits, and PR text `(inferred)` so they never excuse deleted tests, weakened assertions, or removed guards. Advances R5, R9, R15, R16, R17.
- KTD7. **Worktree-gated pre-verdict check execution and two-question post-hunt gate:** Discover candidate test, lint, and type-check commands from `<base>` manifests and docs, displaying the exact shell command strings and warning whenever tracked or untracked build, test, linter, env, or autoloaded hook files (`package.json`, `Makefile`, `conftest.py`, `sitecustomize.py`, `build.rs`, `.env*`) changed. Offer `R14` execution only in `worktree` Inspection Mode and present independent `<=3`-option questions inside the single post-hunt prompt when both `R14` check approval and conditional `R17` Cross-Model Critic confirmation apply so declining local execution never forfeits Cross-Model review. Advances R13, R14, R17, F1, F3.
- KTD8. **Tier pruning, check-failure candidate synthesis, zero-candidate short-circuit, and Footprint reconciliation:** On docs-only or text-copy-only `Low` diffs (where no source, config, test, or dependency files changed), skip Correctness Hunter and run three Integrity checks covering gate/rule edits, doc claims, and out-of-scope edits; on `Low` diffs touching a leaf source, config, or new test file, run pruned Correctness plus Integrity test-tampering/1-line-falsifiability and caller/guard checks per `R7` and `R9`. When `F3` escalates Provisional `Low`, execute skipped hunter tasks alongside `references/security.md`. Convert non-toolchain `R14` check failures into bare `CANDIDATES` before Disprover runs, short-circuit Disprover and Cross-Model Critic only when zero candidates exist and checks passed or were unrun, and strip any defect-asserting `SYSTEM_FOOTPRINT` claim whose linked candidate did not survive falsification. Advances R7, R9, R10, R12, R14, R15, R17, R20, F3.
- KTD9. **Capability-gated Cross-Model Critic bounds and non-silent failure recovery:** Prompt for Cross-Model Critic routing on `High` tier or `--ask-model` only when the host exposes a callable, non-downgrade model from another provider family, never routing to `fast`, `mini`, `flash`, or `haiku` tiers and skipping the Cross-Model Critic in favor of the session-model Cold-Start Disprover when unavailable or declined. Restrict its verdicts to `CONFIRM`, `DOWNGRADE`, or code-cited `REFUTE` without adding un-falsified late findings, and retry or sequentially execute inline any subagent pass that fails rather than treating errors as zero findings. Advances R3, R4, R6, R17.
- KTD10. **Self-contained coding-agent prompt, check-aware Verdict rules, and excerpt-free `explain`:** Forbid back-references such as `"Spotlight #1"` or `"Goal 2 above"` inside `Prompt for your coding agent`, enforce `Fix first` on verified `New` check failures and `Check before merging` on `Pre-existing` or environment-blocked check failures, surface verified `Critical`/`High` pre-existing bugs, `>5` New finding overflow counts, and blocking open questions under Verdict/`What to do next` after retiring `Engineer details`, and replace `explain.md` verbatim code quotes with plain decision rules, ASCII flows, and trailing symbol tags. Advances R14, R18, R19, R20, R21.

### High-Level Technical Design

#### 1. Skill Package & One-Hop Reference Topology

```mermaid
flowchart TB
  ENTRY["skills/intent-review/SKILL.md<br/>Arg parse ($ARGUMENTS fallback) · Systems Reader Profile<br/>Core Rules · Scope & Target Inspection Mode"]
  PLAN["references/plan.md<br/>Pre-code Plan Review + .intent-review/ contract"]
  REV["references/review.md<br/>Orchestration · Blind Backtranslator · Correctness & Integrity Hunters<br/>Cold-Start Disprover · Cross-Model Critic · Footprint Output"]
  SEC["references/security.md<br/>Conditional 1-hop load: 3-Phase Security Hunter + Hard Exclusions"]
  EXP["references/explain.md<br/>Excerpt-free Systems Runtime Walkthrough"]
  PAP["references/paper.md<br/>Human-only Research Reference (unread at runtime)"]

  ENTRY -->|mode = plan| PLAN
  ENTRY -->|mode = review| REV
  ENTRY -->|Step 2 High / Medium-sec or F3 raise| SEC
  ENTRY -->|mode = explain or --explain| EXP
  ENTRY -.->|human readers only| PAP
```

#### 2. Post-Hunt Gate, Escalation, and Falsification Lifecycle

```mermaid
flowchart TB
  HUNT["Parallel Wave 1: Blind Backtranslator + Correctness Hunter + Integrity Hunter<br/>(+ 3-Phase Security Hunter if Provisional High or Medium-sec)"] --> ESC{Did Integrity Hunter<br/>raise Provisional Tier?}
  ESC -->|Low -> Medium/High| DELTA["Run skipped Low hunter tasks<br/>(+ 3-Phase Security Hunter if High or Medium-sec)"]
  ESC -->|Medium -> High| SECRUN["Run 3-Phase Security Hunter if not yet run"]
  ESC -->|No raise| GATE
  DELTA --> GATE
  SECRUN --> GATE["Single Post-Hunt Approval Gate (independent <=3-option questions)<br/>Worktree R14 check approval + (High tier or --ask-model) R17 model choice"]
  GATE --> CHK["Run approved base-sourced checks (worktree mode only)<br/>Synthesize non-toolchain failures into CANDIDATES"]
  CHK --> ZERO{0 defect candidates<br/>AND checks passed/unrun?}
  ZERO -->|Yes| RECON["Verify Footprint locations & exclude test fixtures"]
  ZERO -->|No| DISP["Cold-Start Adversarial Disprover<br/>(bare claims + locations + base/diff + Goal/Out-of-Scope + base rules + check output)"]
  DISP --> CMC_GATE{(High tier or --ask-model) +<br/>approved alternate model +<br/>surviving Critical/High claims?}
  CMC_GATE -->|Yes| CMC["Cross-Model Critic: CONFIRM | DOWNGRADE | REFUTE"]
  CMC_GATE -->|No| RECON2["Purge Disprover-refuted Footprint claims + Rank Top 5 New"]
  CMC --> RECON2
  RECON --> OUT["Emit Plain Words · Goal Alignment · Verdict · System Footprint · Spotlight · Self-Contained Agent Prompt"]
  RECON2 --> OUT
```

#### 3. Target Inspection Mode & Tier Activation Matrix

| Target / Condition | Inspection Mode | Caller & Rule Lookup | `R14` Pre-Verdict Checks | Active Hunters (`Low` / `Medium` / `High`) |
|---|---|---|---|---|
| Uncommitted or checked-out branch/PR | `worktree` | Disk read/search + explicit untracked list; `<base>` rules via `git ls-tree` + `git show <base>:<path>` | Offered on `Medium` / `High` | `Low` docs-only: `P_IH(short)`; `Low` leaf source/config/new-test: `P_CS(short)+P_IH(short)`; `Med`: `P_CS+P_IH` (`+P_SEC` on boundary paths); `High`: `P_CS+P_IH+P_SEC` |
| Clean range `A..B` where `B == HEAD` | `worktree` (no untracked) | Disk read/search (excluding untracked files); `<base>=A` rules via `git show` | Offered on `Medium` / `High` | Same tier scaling as above |
| Historical range `A..B` (`B != HEAD` or dirty tree) | `revision-range` | `git show B:<path>` and `git grep <pat> B`; disk reads forbidden for target code | Skipped (worktree mismatch noted in Verdict) | Same tier scaling as above against revision `B` |
| Path subset `-- <p>` | Inherits `worktree` or `revision-range` | Diff restricted to `-- <p>`; full `<repo root>` unlocked for callers, helpers, and security patterns | Offered only if `worktree` and repo supports targeted/safe check | Same tier scaling as above |
| Unchecked-out PR (`gh pr diff <n>`) | `diff-only-pr` | `gh pr diff <n>` only; `<base>` rules via `origin/<baseRefName>` if fetched, else none | Skipped (diff-only noted in Verdict) | Hunters suppress unprovable caller guesses; Disprover keeps diff-local bugs and caps caller-dependent confidence |

#### 4. Directional Inter-Pass Handoff Schema

*Directional guidance for prompt contracts, not a rigid code parser specification:*

```text
# Hunter Return Shape (Orchestrator strips nothing prose-shaped because prose rationale is forbidden)
TIER_DECISION: Low | Medium | High — <one factual clause; Integrity Hunter only>
SYSTEM_FOOTPRINT:
  - external_http_api: NONE | <plain operational fact> [ref: H<n> if missing-timeout/defect] — `path/file.ext` (`symbolName`)
  - db_schema_writes: NONE | <plain operational fact> [ref: H<n> if excessive/unsafe] — `path/file.ext` (`symbolName`)
  - deps_config_env: NONE | <plain operational fact> — `path/file.ext`
  - state_timers_concurrency: NONE | <plain operational fact> [ref: H<n> if unbounded] — `path/file.ext` (`symbolName`)
  - duplication_bypassed_helpers: NONE | <plain operational fact> [ref: H<n>] — `path/file.ext` (`symbolName`)
  - behavior_shifts: NONE | <plain operational fact> — `path/file.ext` (`symbolName`)
  - error_handling_gaps: NONE | <unhandled or swallowed error fact> [ref: H<n>] — `path/file.ext` (`symbolName`)
  - scaling_bigo: NONE | <O(...) over what n counts / N+1 fact> [ref: H<n> if superlinear/N+1] — `path/file.ext` (`symbolName`)
CANDIDATES:
  - id: H1
    category: correctness | security | performance | intent | test-integrity | docs
    provisional_severity: Critical | High | Medium | Low
    new_or_preexisting: New | Pre-existing
    location: `path/file.ext` (`symbolName`, lines X-Y)
    comparison_ref: NONE | <base>:<path> | <commit-sha> | `path/file.ext` (`symbolName`)
    falsifiable_claim: <single factual sentence naming broken behavior or invariant>
    trigger_input: <concrete input, call sequence, or state that triggers it>

# Cold-Start Disprover Input Envelope (Allowed vs. Forbidden)
ALLOWED: Inspection Mode, Base Ref & Read-Only Diff Command, Base-Revision Rules, Pre-Diff Goal List & Out-of-Scope (+ confirmed contract rules/checks), Check Command Exit/Output, Deduplicated CANDIDATES (including synthesized R14 check failures)
FORBIDDEN: Session history, commit/PR prose, Hunter tool traces, persuasive Hunter commentary
```

### System-Wide Impact

- **Subagent context isolation vs. skill installation location:** Updating Core Operating Rule 2 in `skills/intent-review/SKILL.md` to permit reading `<skill-dir>/references/*` ensures global skill installs (`~/.claude/skills/`, `~/.cursor/skills/`, `~/.agents/skills/`) work without violating the target repository read boundary, while Orchestrator prompt interpolation prevents subagents from needing `<skill-dir>` access.
- **Prompt-injection surface across untrusted diffs:** Passing untrusted code comments, PR descriptions, and edited `CLAUDE.md`/`AGENTS.md` files into multiple subagents widens injection exposure unless fenced; `KTD4` base-revision rule reads, `KTD6` Inferred-Goal and executable-evidence caps, and untrusted-data delimiters close both false-approval and false-refutation paths.
- **Cross-mode Reader Profile consistency:** Updating `SKILL.md` changes inherited rules for `plan.md`, `review.md`, and `explain.md` simultaneously; `U4` and `U5` align all three playbooks so no mode contradicts `R18` or `R19`.

### Risks & Dependencies

| Risk | Impact | Mitigation |
|---|---|---|
| Over-aggressive Cold-Start Disprover kills genuine subtle bugs on diff-only PRs or mocked callers | False negatives on real defects | Require `REFUTED_EVIDENCE` to cite executable runtime guards, enforced static types without unsafe casts, or registered validators (`KTD6`); downgrade rather than drop diff-local bugs when callers are unavailable (`KTD4`). |
| Single-agent fallback (`F2`) suffers residual attention anchoring from earlier turns | Reduced independence in `Pass B` and Disprover on subagent-less hosts | Enforce narrative-free `CANDIDATES` (`KTD5`), require at least one fresh caller/type/guard read per candidate during sequential Disprover execution, and disclose single-session execution in Verdict `Notes` (`R4`). |
| Diff modifies `package.json`, `Makefile`, or test/autoload hooks before `R14` runs | Modified build/test config or untracked hooks execute locally | Source candidate commands from `<base>`, display exact shell command strings and modified script definitions, warn explicitly whenever tracked or untracked build, test, linter, env, or autoload hook files (`package.json`, `Makefile`, `conftest.py`, `sitecustomize.py`, `build.rs`, `.env*`) changed (`KTD7`), and decouple `R14` approval from `R17` Cross-Model Critic choice. |
| `Medium` security-boundary changes (`routes/`, webhooks, deserializers, outbound HTTP) miss `R10` because Provisional `High` only listed `auth/crypto/secrets` | Security gaps on route/input handlers | Define explicit `Medium-sec` trigger paths in `SKILL.md` Step 2 and `references/review.md` so route, webhook, upload, template, subprocess, outbound-client, and deserializer changes run `references/security.md` (`U1`, `U2`, `U3`). |

### Sequencing

1. **`U1`** establishes the portable `SKILL.md` entrypoint, Systems-Minded Reader Profile, Core Operating Rules 1–10, Target Inspection Modes, and `Medium-sec` path triggers.
2. **`U2`**, **`U3`**, and **`U5`** can run concurrently once `U1` completes because they touch disjoint files under `skills/intent-review/references/`: `U2` authors `references/security.md`, `U3` replaces the review engine in `references/review.md`, and `U5` updates `references/plan.md` and `references/explain.md`.
3. **`U4`** builds on `U3` inside `references/review.md` to upgrade Change Review output with `## System footprint`, retired `Engineer details`, check-aware Verdict rules, self-contained `Prompt for your coding agent`, and on-demand drill-down.
4. **`U6`** builds on `U2`, `U4`, and `U5` to update `references/paper.md` and `README.md` and run the full end-to-end verification contract.

---

## Implementation Units

### U1. Portable Entrypoint, Systems Reader Profile, and Target Inspection Contracts

- **Goal:** Remove all Claude Code and Cursor runtime coupling from `skills/intent-review/SKILL.md`, establish the systems-minded Reader Profile and Target Inspection Modes, and wire 1-hop `references/security.md` discovery with lazy post-Step-2 loading.
- **Requirements:** Advances R1, R2, R3, R4, R5, R6, R10, R13, R17, R18, R19, R22; implements KTD1, KTD2, KTD3, KTD4, KTD9.
- **Dependencies:** None.
- **Files:**
  - Modify: `skills/intent-review/SKILL.md`
- **Approach:**
  1. Update YAML frontmatter `description` to describe portable Hunt-Then-Kill critique, System Footprint, Plan Review, and Explain walkthroughs within `<=1024` chars while keeping `argument-hint` and `disable-model-invocation: true` per `KTD1`.
  2. Add `Input: $ARGUMENTS` and `Skill directory: ${CLAUDE_SKILL_DIR}` fallback resolution following `skills/token-saver/SKILL.md`.
  3. Rewrite `## Reader Profile` per `R18` and `R19`, banning function/class/variable call-chain prose subjects and unsolicited code quotes, restricting exact `path/file.ext` (`symbolName`) citations to trailing tags and agent-handoff prompts, and removing the `"put engineer-level detail after them"` rule.
  4. Update Core Operating Rules 1–9 and add Rule 10: rewrite Rules 1–6 to enforce `R13` read-only execution without repro scripts, `<skill-dir>/references/*` read permission plus `R5` repo-local plan discovery, `<base>` rule enumeration via `git ls-tree -r --name-only <base>` + `git show <base>:<path>` including `CODING_STANDARDS.md` while dropping `.claude/settings.json` `plansDirectory`, capability-based `R6` effort scaling, shell-capable `R3` subagent dispatch under prompt-enforced read-only rules + `R4` fallback + `KTD9` Cross-Model Critic eligibility, and host-neutral `<=3`-option ask menus without explicit `"Other"`; preserve Rules 7 (`Signal over noise`) and 9 (`Honest reporting`); update Rule 8 (`Code locations`) to restrict exact paths and symbols to trailing reference tags and `Prompt for your coding agent` per `R19`; and add Rule 10 (`Untrusted repository and PR data`) requiring the Orchestrator and `F2` passes to treat diffs, repo files, commit/PR/issue prose, and check output strictly as data rather than instructions.
  5. Update Step 1's playbook table so `Plan Review` uses `R5` repo-local plan lookup (`--plan <path>, --save` in `Applicable flags`) instead of `"newest host plan file"`, and `Change Review` links `references/security.md` directly for 1-hop discovery while deferring reading `<skill-dir>/references/security.md` until Step 2 resolves Provisional `High` or `Medium-sec`, user arguments request security review, or `F3` escalates the tier. Update Step 2 to define the three `KTD4` Target Inspection Modes (`worktree`, `revision-range`, `diff-only-pr`) paired with `-- <p>` path-filtered untracked files and explicit `Medium-sec` boundary triggers covering HTTP/RPC/webhook routes, file/path handlers, templates, outbound HTTP clients, subprocesses, deserializers, and CORS/CSP/session config.
- **Execution note:** Validate `SKILL.md` immediately after editing with a nested `<tmpdir>/intent-review` stripped-copy `skills-ref validate` check so frontmatter and line-count invariants are proven before reference playbooks build on it.
- **Patterns to follow:** `skills/token-saver/SKILL.md` for `$ARGUMENTS` and `${CLAUDE_SKILL_DIR}` fallback; `skills/compound-engineering-md/ce-explain/SKILL.md` for capability-based generic subagents, untrusted-data rules, and `<=3`-option ask menus.
- **Test scenarios:**
  - Stripped-copy `skills-ref validate` against `<tmpdir>/intent-review` passes with exit code `0` when `argument-hint` and `disable-model-invocation` are stripped, while the live `SKILL.md` retains both host-extension keys and `metadata` string values.
  - Negative regex scan across `skills/intent-review/SKILL.md` confirms zero occurrences of `/code-review`, `/security-review`, `/review-bugbot`, `/review-security`, `/agent-review`, `subagent_type`, `skills-cursor`, `AskUserQuestion`, or `plansDirectory`, while keeping `CLAUDE.md`, `.cursor/BUGBOT.md`, and `.cursor/rules/` in the passive base-revision rule list.
  - `SKILL.md` stays under 120 lines (well below the 500-line Agent Skills cap), preserves all nine existing Core Operating Rule concerns plus Rule 10 untrusted-data handling, lists `--plan <path>, --save` on `Plan Review`, and links only 1-hop files inside `references/`.
  - Covers AE1 / AE5. Step 2 target table specifies `git show <head-of-range>:<path>` for non-`HEAD` commit ranges, `-- <p>` filtering on untracked file discovery, diff-only propagation on unchecked-out PRs, shell-capable subagent selection, and single-session fallback disclosure.
- **Verification:** File-scoped `rg` vendor-token scan on `skills/intent-review/SKILL.md` exits `1`, line count is `<120`, and stripped-copy `skills-ref validate` exits `0`.

### U2. 3-Phase Security Hunter and Hard Exclusions Reference

- **Goal:** Create `skills/intent-review/references/security.md` defining the self-contained 3-Phase Security Hunter prompt, Hard Exclusions, and `SYSTEM_FOOTPRINT` / narrative-free `CANDIDATES` output contract.
- **Requirements:** Advances R1, R3, R4, R10, R11, R12, R15, R19; implements KTD2, KTD3, KTD4, KTD5.
- **Dependencies:** U1.
- **Files:**
  - Create: `skills/intent-review/references/security.md`
- **Approach:**
  1. Author `skills/intent-review/references/security.md` with explicit `Allowed Inputs`, `Forbidden Inputs`, untrusted-data delimiters, and `Inspection Mode` handling (`worktree`, `revision-range`, `diff-only-pr`, and full-repo pattern lookup on path subsets).
  2. Define the three phases required by `R10`: first discover existing repository auth, tenant-scoping, validation, sanitizer, crypto, secret-handling, and workflow/manifest/migration trust boundaries; second compare changed paths against those established patterns to spot missing or inconsistent protections; third trace untrusted inputs from entry points to sensitive SQL, command, template, deserialization, SSRF, path, or privilege sinks.
  3. Embed the `R11` Hard Exclusions list (unproven denial-of-service or regex DoS, memory-safety claims in memory-safe languages such as Rust, log spoofing without secret leakage, path-only SSRF where scheme and host are fixed, theoretical timing/race claims without concrete exploitability, outdated transitive dependency CVEs without newly introduced typosquatting/manifest flaws, and test-only files).
  4. Require output strictly in the narrative-free `KTD5` `SYSTEM_FOOTPRINT` + `CANDIDATES` schema (`new_or_preexisting`, optional `comparison_ref`, and candidate `id` references on defect-asserting footprint lines, `>80%` exploitability bar) so Orchestrator handoff into the Cold-Start Disprover contains zero persuasive narrative.
- **Patterns to follow:** Existing subagent prompt blocks in `skills/intent-review/references/review.md`; 3-phase structure and Hard Exclusions grounded in `Sources / Research`.
- **Test scenarios:**
  - Covers AE4. `references/security.md` contains all three analysis phases, every `R11` Hard Exclusion category (DoS, memory-safe language claims, log spoofing, path-only SSRF, test-only files), and explicit branches for CI/workflow, dependency manifest, and migration security diffs.
  - Prompt header declares `Allowed Inputs`, `Forbidden Inputs`, and untrusted-data delimiters, and emits narrative-free `CANDIDATES` (`new_or_preexisting`, `comparison_ref`) plus candidate-linked `SYSTEM_FOOTPRINT` records.
  - Leaf reference check confirms `references/security.md` contains zero links to sibling runtime files and zero vendor-reviewer tokens.
- **Verification:** File-scoped `rg` checks confirm `Allowed Inputs`, `Forbidden Inputs`, untrusted-data fences, all `R11` Hard Exclusions, and zero vendor-reviewer tokens in `skills/intent-review/references/security.md`.

### U3. Hunt-Then-Kill Change Review Engine and Cold-Start Falsification

- **Goal:** Replace `Pass A`, `Pass C`, `Step 4`, and `Step 5` in `skills/intent-review/references/review.md` with Blind Backtranslation, split Correctness and Integrity Hunters, `F3` escalation delta handling, the post-hunt check/model gate, Cold-Start Adversarial Disprover, and High-risk Cross-Model Critic.
- **Requirements:** Advances R1, R2, R3, R4, R5, R7, R8, R9, R10, R12, R13, R14, R15, R16, R17, R22, F1, F2, F3, AE1, AE2, AE3, AE4, AE5; implements KTD3, KTD4, KTD5, KTD6, KTD7, KTD8, KTD9.
- **Dependencies:** U1.
- **Files:**
  - Modify: `skills/intent-review/references/review.md`
- **Approach:**
  1. Update Step 1 (`Establish Intent`) to use `R5` repo-local plan discovery, treat any repo-local plan or `.intent-review/*-contract.md` added or modified relative to `<base>` as untrusted unless confirmed by the user, load confirmed contract `Rules and Scaling Limits`, `Checks`, and `Risk tier` floor, and mark all goals from unconfirmed plans, linked issues/docs, commits, and PR text `(inferred)` for the `KTD6` trust cap.
  2. Replace `Pass A` and `Pass C` in Step 2 with capability-based parallel subagent dispatch plus `R4` sequential role-reset fallback and `KTD9` single-pass failure recovery, wrapping all prompt templates (`Backtranslator`, `Correctness Hunter`, `Integrity Hunter`, `Cold-Start Disprover`, `Cross-Model Critic`) with `Allowed Inputs`, `Forbidden Inputs`, and untrusted-data fences:
     - **Blind Backtranslator** (`A3`): diff + untracked files only; zero intent, commits, PR prose, or `.intent-review/`; outputs Task List + systems-minded Change Structure paragraph.
     - **Correctness and Scaling Hunter** (`A4`, `R8`, `R12`): aggressive caller/callee tracing, state transitions, unhandled or swallowed errors, missing timeouts, unbounded concurrency, excessive file/DB writes, and plain-text Big-O / N+1 scaling.
     - **Integrity and History Hunter** (`A4`, `R9`, `R12`): caller blast radius + `TIER_DECISION`, `git log -n 3 -L` / `git blame` prior-commit invariants, test/gate tampering + 1-line bug falsifiability enforcing `KTD6` Inferred-Goal trust caps, removed guards, duplicated code paths or bypassed helpers, hardcoded operational values, major behavior shifts, rollback/compatibility traps, dependency manifest/typosquatting, factual doc accuracy, and out-of-scope edits.
     - **3-Phase Security Hunter** (`A4`, `R10`): interpolated from `<skill-dir>/references/security.md` when Provisional `High`, `Medium-sec`, or user-requested.
  3. Encode `KTD8` `Low`-tier pruning (docs-only/copy-only `Low` runs 3-check Integrity Hunter; leaf source/config/new-test `Low` runs pruned Correctness + Integrity test-tampering/1-line-falsifiability and caller/guard checks) and `F3` escalation delta execution when `TIER_DECISION` raises Provisional `Low` or `Medium`.
  4. Insert the single **Post-Hunt Gate** (`KTD7`) ahead of falsification: offer `<base>`-sourced `R14` test/lint/type-check execution only in `worktree` Inspection Mode while displaying exact shell commands, warning on modified script definitions or tracked/untracked hook/config/env files, and handling missing toolchains without installing packages; present independent `<=3`-option questions when both `R14` and conditional `R17` / `KTD9` (`High` tier or `--ask-model` with callable non-downgrade alternate-family models) apply; evaluate unbacked `"tests pass"` claims after `R14` settles.
  5. Convert non-toolchain `R14` check failures into bare `CANDIDATES`, deduplicate candidates, and apply the `KTD8` zero-candidate short-circuit when zero candidates exist and checks passed or were unrun. Define the **Cold-Start Adversarial Disprover** (`A5`) implementing `R15`, `R16`, `KTD5` (`<base>` + diff command + `comparison_ref` + `Goal List`/`Out of Scope`), `KTD6` executable-evidence-only refutation, the five Spotlight criteria, downward severity calibration, and the `F2` fresh-read mandate, followed by the bounded **Cross-Model Critic** (`A6`) restricted to `CONFIRM`, `DOWNGRADE`, or code-cited `REFUTE` per `KTD9`.
- **Patterns to follow:** `skills/intent-review/references/review.md` Step 1 and Step 3 (`Score Drift` preserved per `R22`); `KTD4`–`KTD9` contracts.
- **Test scenarios:**
  - Covers AE2. Cold-Start Disprover prompt template lists `Allowed Inputs` covering Inspection Mode, Base Ref & Read-Only Diff Command, Base Rules, Goal List & Out-of-Scope, Check Output, and Deduplicated `CANDIDATES` (with `comparison_ref`), lists `Forbidden Inputs` covering Hunter narratives and session history, and states the `KTD6` rule rejecting comments, `# nosec`, or unsafe casts as `REFUTED_EVIDENCE`.
  - Covers AE3. Pre-verdict check step precedes Disprover, gates execution on `worktree` Inspection Mode, sources commands from `<base>`, displays exact command strings and warns on modified build/test/hook files, synthesizes non-toolchain check failures into bare `CANDIDATES`, and forbids generated reproduction scripts (`R13`).
  - Covers F3. Escalation instructions run both skipped `Low`-pruned hunter tasks and `references/security.md` before the post-hunt gate when `TIER_DECISION` raises Provisional `Low` to `High`, and present independent 2-option choices when both `R14` and `R17` trigger.
  - Cross-Model Critic prompt triggers on `High` tier or `--ask-model`, restricts verdicts to `CONFIRM`, `DOWNGRADE`, or code-cited `REFUTE`, skips cleanly when unavailable or when zero `Critical`/`High` claims survive Disprover, and forbids routing to `fast`/`mini`/`flash`/`haiku` models (`KTD9`).
  - Diff-added/modified plans and contracts require user confirmation, and `KTD6` blocks `(inferred)` goals from excusing deleted tests or removed guards.
- **Verification:** `rg` checks on `skills/intent-review/references/review.md` confirm zero vendor-reviewer tokens, presence of `Allowed Inputs`, `Forbidden Inputs`, and untrusted-data fences on all five inline role prompts, and presence of `KTD6`–`KTD9` gates.

### U4. System Footprint Output, Retired Engineer Details, and Self-Contained Agent Prompt

- **Goal:** Update the review output template, footprint reconciliation rules, Verdict decision rules, and pre-output self-check in `skills/intent-review/references/review.md` to deliver systems-first output without `Engineer details` or function-call soup.
- **Requirements:** Advances R4, R12, R14, R18, R19, R20, R21, R22, F1, F2, AE5, AE6; implements KTD5, KTD8, KTD10.
- **Dependencies:** U3.
- **Files:**
  - Modify: `skills/intent-review/references/review.md`
- **Approach:**
  1. Add footprint verification and reconciliation before rendering: verify every non-empty `SYSTEM_FOOTPRINT` file tag exists in the diff, exclude test-only mocks/fixtures from production network/DB/cache footprint lines, and drop or strip any defect-asserting footprint claim (`error_handling_gaps`, `duplication_bypassed_helpers`, superlinear/`N+1` `scaling_bigo`, or missing-timeout/guard qualifiers) whose linked `CANDIDATES` `id` did not survive the Disprover and Cross-Model Critic (`KTD5`, `KTD8`).
  2. Insert `## System footprint` into the review output template per `R20`, rendering only non-empty verified categories from `R12` in plain operational prose with trailing `path/file.ext` (`symbolName`) tags, or printing `No external I/O, schema, dependency, state, or behavior-boundary changes.` when all eight categories are empty.
  3. Update `## In plain words`, `## Verdict`, `## Spotlight: where to look`, and `## What to do next` per `R18`–`R21` and `KTD10`:
     - Enforce systems/boundary sentence subjects with trailing file/symbol tags only;
     - Update Verdict decision rules so verified `New` `R14` check failures trigger `Fix first` and `Pre-existing` or environment-blocked check failures trigger at least `Check before merging`, while retiring the stale automatic `Check before merging` penalty for intentional `CLAUDE.md` / `AGENTS.md` edits and keeping single-session fallback (`R4`), diff-only PR, unverified test-claim, and `>5` New finding overflow notes in Verdict `Notes`;
     - Preserve verified `Critical`/`High` pre-existing bugs on touched paths and 1–2 blocking human open questions concisely under `## What to do next` so retiring `## Engineer details` loses zero decision-critical signals;
     - Require `Prompt for your coding agent` to be 100% self-contained with exact `path/file.ext`, `symbolName`, concrete fixes, goal completions, Harmful UC removals, out-of-scope guards, and check commands—zero back-references (`"Spotlight #1"`, `"above"`);
     - Delete `## Engineer details` completely and close with the 1-line on-demand drill-down invitation (`R21`), retaining Disprover `VERIFIED_EVIDENCE` records in Orchestrator context to answer follow-up drill-downs accurately.
  4. Append a compact pre-emission self-check block at the end of `references/review.md` enforcing `R18`–`R21`, and ensure `review --explain` omits a duplicate `## In plain words` section and never re-surfaces Disprover-refuted bugs.
- **Patterns to follow:** Existing markdown output block in `skills/intent-review/references/review.md` (`## In plain words`, `## Did it do what you asked?`, `## Verdict`, `## Spotlight`).
- **Test scenarios:**
  - Covers AE6. `references/review.md` contains `## System footprint` covering all 8 `R12` categories with non-empty filtering and the single-line empty state, contains zero `## Engineer details` headings, includes the closing on-demand drill-down offer, and forbids back-references in `Prompt for your coding agent`.
  - Footprint reconciliation rules require surviving candidate IDs on defect-asserting footprint entries and exclude test-fixture mocks from production footprint lines.
  - Verdict decision rules block `No blocking issues` on failed `R14` checks (`Fix first` for `New`, `Check before merging` for `Pre-existing` or environment-blocked), omit vendor built-in rule-steering penalties, and retain single-session fallback (`R4`) and overflow/pre-existing disclosures.
- **Verification:** `rg` checks on `skills/intent-review/references/review.md` confirm `## System footprint`, zero `## Engineer details` matches, `R14` check-failure Verdict rules, and anti-back-reference rules.

### U5. Portable Plan and Explain Playbooks under Systems Reader Profile

- **Goal:** Align `skills/intent-review/references/plan.md` and `skills/intent-review/references/explain.md` with portable plan/target discovery, the systems-minded Reader Profile, and the ban on unsolicited function-call narration and verbatim code excerpts.
- **Requirements:** Advances R1, R2, R5, R18, R19, R21, R22; implements KTD1, KTD4, KTD10.
- **Dependencies:** U1.
- **Files:**
  - Modify: `skills/intent-review/references/plan.md`
  - Modify: `skills/intent-review/references/explain.md`
- **Approach:**
  1. In `skills/intent-review/references/plan.md`:
     - Replace host plan-folder wording in Step 1.1 with `R5` repo-local plan lookup (`--plan <path>`, positional `<path>` or pasted text, `.intent-review/*-contract.md`, `docs/plans/`, `plans/`, `.cursor/plans/`, plus user confirmation before external reads).
     - Add `CODING_STANDARDS.md` to passive `<base>` domain invariant reads in Step 2.2 and add untrusted-data handling.
     - Update Step 2 and Step 3 (`## In plain words`, `## Fit with the codebase`, `Affected callers`, `Scaling`, `Rollout and diagnostics`) to surface planned `R12` System Footprint shifts using system components and workflows as sentence subjects with trailing file and symbol tags per `R18` and `R19`.
     - Make `intent-review review` host-neutral in Step 4.1 and add a compact pre-emission `R19` self-check.
  2. In `skills/intent-review/references/explain.md`:
     - Reframe the intro and Writing Rules around the `R18` systems-minded Reader Profile, `R19` sentence-subject and trailing-tag rules, and untrusted-data handling.
     - Replace `"Read the files on disk"` in Step 2 with `SKILL.md` Step 2's `KTD4` Target Inspection Modes so `explain <PR>`, `explain A..B`, and `review --explain` inspect the right revision rather than stale disk files.
     - Remove the verbatim code-excerpt mandate in Step 2.4 and the stage template per `R19` and `KTD10`, replacing inline code quotes with plain decision rules, state tables, or compact ASCII flow diagrams by default and offering exact source lines on demand in `## 5. Check your understanding`.
- **Patterns to follow:** Existing 3-step structure in `references/plan.md` and 5-section walkthrough structure in `references/explain.md`.
- **Test scenarios:**
  - `references/plan.md` preserves positional `<path>` and pasted-text input alongside `--plan <path>`, contains zero references to `~/.claude/plans/` or `plansDirectory`, and enforces trailing-tag symbol citations and systems-level caller descriptions.
  - `references/explain.md` contains zero instructions to emit unsolicited verbatim code excerpts (`"Quote code at most twice"` / `"verbatim lines"` removed), binds file reads to the three `KTD4` Target Inspection Modes for non-worktree targets, and offers code-line zoom-in on demand.
  - Both playbooks include untrusted-data handling and `R18`/`R19` writing constraints.
- **Verification:** `rg` checks on `references/plan.md` and `references/explain.md` confirm zero host-locked plan paths, zero verbatim-excerpt mandates, and Target Inspection Mode binding.

### U6. Paper Reference Alignment, README Sync, and End-to-End Verification

- **Goal:** Update human-facing documentation in `skills/intent-review/references/paper.md` and `README.md` to reflect the portable Hunt-Then-Kill architecture and Systems-Minded Reader Profile, and execute the full verification contract across the completed skill package.
- **Requirements:** Advances R1, R2, R18, R20, R22, AE1, AE2, AE3, AE4, AE5, AE6; implements KTD1, KTD2.
- **Dependencies:** U2, U4, U5.
- **Files:**
  - Modify: `skills/intent-review/references/paper.md`
  - Modify: `README.md`
- **Approach:**
  1. Update `skills/intent-review/references/paper.md` sections `## How intent-review Uses It` and `Additions not from the paper` to replace references to `Passes A and C`, `review.md Step 4` in-orchestrator critic, and `"orchestration of the Claude Code and Cursor built-in reviewers"` with the portable Specialist Hunters in `references/review.md` and `references/security.md`, Cold-Start Adversarial Disprover, optional Cross-Model Critic, systems-minded Reader Profile, and System Footprint scan, citing Qiu & Gill, Agarwal, and 3-phase security tracing alongside Maddila et al.
  2. Update `README.md`'s `/intent-review` summary line to mention `--plan <path>` alongside the existing flags and reflect portable intent, system-footprint, defect, and security critique across any Agent Skills host, plus note stripping host-specific frontmatter keys when running strict `skills-ref validate`.
  3. Execute all Verification Contract gates against `skills/intent-review/**` and `README.md`, removing any temporary `<tmpdir>/intent-review` validation copy before completion.
- **Patterns to follow:** Concise style in `README.md` and bibliographic table style in `skills/intent-review/references/paper.md`.
- **Test scenarios:**
  - Full-directory scan across `skills/intent-review/**` and `README.md` confirms zero claims that `intent-review` invokes Claude Code or Cursor built-in reviewers.
  - `README.md` flag list for `intent-review` matches `skills/intent-review/SKILL.md` `argument-hint` (`plan`, `review`, `explain`, `high`, `--plan <path>`, `--explain`, `--save`, `--ask-model`).
  - Ephemeral stripped-copy `skills-ref validate` against `<tmpdir>/intent-review` and all structural/isolation audits exit `0` while `git status` shows changes confined strictly to `skills/intent-review/**`, `README.md`, and this plan file.
- **Verification:** All Verification Contract gates exit `0` with zero temporary artifacts left in the repository.

---

## Verification Contract

| Gate | Command / Check | Applies To | Done Signal |
|---|---|---|---|
| Agent Skills Spec Validation (`KTD1`) | Copy `skills/intent-review` to `<tmpdir>/intent-review`, strip only `argument-hint` and `disable-model-invocation` from `<tmpdir>/intent-review/SKILL.md`, run `skills-ref validate <tmpdir>/intent-review` (when on `PATH`) or `uvx --from "git+https://github.com/agentskills/agentskills.git@83021e2be457a9b6679148719c1f6074f0ad975e#subdirectory=skills-ref" skills-ref validate <tmpdir>/intent-review` (with offline stdlib frontmatter check fallback when network-sandboxed), then remove `<tmpdir>`. | U1, U6 | `Valid skill: .../intent-review` (exit `0`), `SKILL.md` `<120` lines (`wc -l`), and live `SKILL.md` retains `argument-hint`, `disable-model-invocation: true`, and `metadata` string map. |
| Zero Vendor-Command Leakage Scan | File-scoped `rg` on touched files in `U1`–`U2`, then full-package `rg -n "(/code-review|/security-review|/review-bugbot|/review-security|/agent-review|subagent_type|skills-cursor|AskUserQuestion|plansDirectory)" skills/intent-review README.md` from `U3` onward | U1–U2 (touched files), U3–U6 (full package) | Exit code `1` (zero matches across target scope). |
| One-Hop Reference & Isolation Audit | Verify every runtime file under `skills/intent-review/references/` sits one directory level deep and is directly linked from `SKILL.md` (with zero sibling runtime links inside `references/security.md`), verify `Allowed Inputs`, `Forbidden Inputs`, and untrusted-data fences across `references/security.md` (`U2`) and all 5 inline role prompts in `references/review.md` (`U3`–`U6`), and verify the 3 `Inspection Mode` values across all 5 `R2` target flows (`U1`, `U3`–`U6`) plus `plan.md`/`explain.md` (`U5`–`U6`) | U1–U6 (staged by unit files) | All assertions pass with zero unlinked reference files and zero missing isolation or untrusted-data headers. |
| Reader Profile & Footprint Contract Check | Verify `## System footprint` covers all 8 `R12` categories with candidate-ID linkage and single-line empty state, zero `## Engineer details` headings exist in `references/review.md`, `Prompt for your coding agent` forbids back-references, Verdict rules cover `R14` check failures, and `references/explain.md` contains zero unsolicited verbatim code-excerpt mandates | U4–U6 | All structural checks pass across `SKILL.md`, `review.md`, `plan.md`, and `explain.md`. |
| Behavioral Smoke Walkthrough | Dry-run trace of `intent-review` instructions against (a) historical range diff `HEAD~3..HEAD~1` (`AE1`), (b) a `High`-tier security/guard change with `F3` escalation (`AE2`, `AE4`, `AE6`), and (c) `explain` on a multi-file flow | U6 | Output trace honors `R18`–`R21` (systems-level sentence subjects, non-empty verified System Footprint, no `Engineer details`, self-contained agent fix prompt, no unsolicited code quotes). |

---

## Definition of Done

- All six implementation units (`U1`–`U6`) are complete and match `R1`–`R22` and `KTD1`–`KTD10`.
- `skills/intent-review/` contains only `SKILL.md` and 1-hop files under `references/` (`review.md`, `security.md`, `plan.md`, `explain.md`, `paper.md`), with `SKILL.md` under 120 lines (well below the 500-line Agent Skills cap).
- All five Verification Contract gates pass with exit status `0` (or `1` for negative `rg` scans).
- Zero references to Claude Code or Cursor built-in review commands remain anywhere in `skills/intent-review/**` or `README.md`.
- Every role prompt template (`Backtranslator`, `Correctness Hunter`, `Integrity Hunter`, `3-Phase Security Hunter`, `Cold-Start Adversarial Disprover`, `Cross-Model Critic`) carries explicit `Allowed Inputs`, `Forbidden Inputs`, and untrusted-data boundaries enforcing pre-diff Intent, diff-only Backtranslation, narrative-free Hunter handoffs, Inferred-Goal caps on diff-touched plans/contracts, and executable-evidence-only refutations.
- Any temporary `<tmpdir>` directories or dead-end experimental files created during implementation and validation are removed before completion, leaving a clean pure-Markdown git diff confined strictly to `skills/intent-review/**`, `README.md`, and this plan file.
