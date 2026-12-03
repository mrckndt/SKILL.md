# Plan Review Playbook (`plan` Mode)

Critique a plan, spec, issue or prompt **before** implementation: is the intent unambiguous, how will the change shift the system's footprint, and which checks would catch a shallow implementation. Write for the reader in `SKILL.md` (`Reader Profile`).

## Step 1: Locate the Plan and Extract Intent

1. **Find the plan**, in this order: a path or plan named in the request, or pasted text; a plan visible in this conversation; a matching `.intent-review/*-contract.md` (plus its `Source plan`); the newest file in `docs/plans/`, `plans/` or `.cursor/plans/` (confirm it with the user). Ask before reading a path outside the repo unless the user passed it. If nothing is found, ask for a path or pasted text and stop.
2. **Extract:** a Goal List (1 to 8 imperative outcome sentences), the focus area the user is least sure about, and what is out of scope.
3. **Ask only when needed:** if goals or key boundaries are missing or ambiguous, ask one consolidated question. Otherwise proceed and state assumed defaults.

## Step 2: Ground the Plan in the Codebase

Check the repository directly instead of trusting claims in the plan:

1. **Targets and callers:** inspect every boundary, interface, route, worker, config or schema the plan touches or imitates, and who upstream and downstream will feel the change.
2. **Invariants:** load rule files from the base revision (`SKILL.md` Core Rule 3) plus nearby docs and tests. Record what the plan must preserve (tenant scoping, auth checks, idempotency, transaction order, backwards compatibility).
3. **Planned footprint:** go through the 12 System Footprint categories from `references/review.md` (network & API, auth & trust, DB schema & writes, files & subprocesses, dependencies & config, state & concurrency, behavior shifts, observability, error handling, duplication & bypassed helpers, complexity, scaling) and note every shift the plan implies.
4. **Simpler alternative:** does an existing helper, middleware, config hook or data model solve part of this with a smaller blast radius?
5. **Scaling:** estimate data volume and call frequency on the planned path; flag nested scans, per-item DB or network calls (N+1), wide locks or unbounded memory, and propose a cheaper design.
6. **Rollout:** behavior when a new flag or setting is unset or off; whether schema or state changes roll back cleanly across mixed versions; which status codes, logs or metrics make failures visible.
7. **Falsifiable checks:** concrete positive, negative, boundary and regression checks (unauthorized or malformed input stays blocked, partial failures roll back, adjacent workflows still work), so an implementer can't pass with happy-path or tautological tests.

## Step 3: Emit the Plan Review

````markdown
## In plain words
<3 to 5 system-level sentences: what capability the plan adds, how it changes data flow or boundaries, and the single most important decision to settle before building.>

## Verdict
- **Readiness**: Ready to build | Revise plan first
- **Decide before building**: <1 or 2 decisions needing user judgment, or "None">

## Goals and boundaries
1. <goal>
- **Ambiguities an agent would guess at**: None | <unspecified behaviors or edge cases>
- **Out of scope**: <workflows, components or files to leave untouched>
- **Your focus area**: <assessment, or "General pass">

## Fit with the codebase
- **Rules to preserve**: <invariants - `path/file.ext`, or "None documented; consider recording them">
- **Planned system footprint**: <shifts across the 12 categories - `path/file.ext` (`symbolName`), or "Contained within existing module boundaries">
- **Simpler alternative**: Plan fits cleanly | <smaller design using existing components - `path/file.ext` (`symbolName`)>
- **Affected callers**: <upstream and downstream effects - `path/file.ext` (`symbolName`)>
- **Scaling**: <Big-O over what `n` counts, or the risk and a cheaper design>
- **Rollout and diagnostics**: <flag-off behavior, rollback safety, failure visibility>

## Checks the implementation must pass
- **Must work**: <input or trigger → expected outcome>
- **Must reject or preserve**: <blocked, malformed, boundary, rollback and regression cases>

## Prompt for your next session
```text
<4 to 8 self-contained lines with no references back to this chat.
Revise plan first: tell the planning agent which ambiguities to resolve, boundaries to lock, invariants and scaling bounds to keep, and checks to add.
Ready to build: tell the coding agent to implement the plan (and honor .intent-review/<slug>-contract.md if saved), with the goals, out-of-scope boundaries, target locations, constraints and the tests to run before `intent-review review`.>
```

*Ask about any boundary, caller or contract rule for the exact source lines.*
````

## Step 4: Save the Contract

Leave the original plan file untouched.

1. With `--save`, save right away. Otherwise ask whether to save a contract for implementation and a later `intent-review review`, or keep the review in chat.
2. Slug: lowercase the plan title, replace runs of characters other than `a-z0-9` with `-`, trim `-`, cut to 64 characters (fallback `plan`). Write only to `<repo root>/.intent-review/<slug>-contract.md`.
3. Before the first save, add `.intent-review/` to the file from `git rev-parse --git-path info/exclude` if it isn't ignored yet, so contracts never show up in a diff.
4. Write:

```markdown
# Contract: <Short Title>

- **Date**: <YYYY-MM-DD>
- **Branch**: <current or planned branch>
- **Target files**: <paths or globs named in the plan>
- **Source plan**: <plan file path(s) or "Chat prompt">

## Goals
1. <goal>

## Out of Scope
- <item>

## Rules and Scaling Limits
- <invariant or complexity bound>

## Checks
- [ ] Must work: <required behavior>
- [ ] Must reject or preserve: <blocked, boundary, failure or regression behavior>
```
