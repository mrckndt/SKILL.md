# Walkthrough Playbook (`explain` Mode)

Explain how a component, workflow, algorithm or change works at runtime, for the reader in `SKILL.md` (`Reader Profile`). This is a guided tour, not a verdict: `intent-review review` covers the System Footprint and verified findings.

## Step 1: Pick the Scenario

1. **Target:** a component, file, symbol, workflow, algorithm, range, PR, path or the current diff. Resolve it with `SKILL.md` Step 2. With no target and no current changes, ask one question for what to explain.
2. **Existing code:** emit all five sections below.
3. **A change (diff, range or PR):** focus on the changed runtime flow, before vs. after. Keep `## 1. Mental model` to the before/now lines, make `## 2. Runtime flow` the core, and in sections 3 and 4 mention scaling and failure points only where the change alters them, naming the matching System Footprint category (for example "scaling & resource growth"). Close by pointing to `intent-review review` for the full footprint and verified findings.

## Step 2: Trace From Source

1. **Runtime order:** follow execution from trigger to outcome (trigger → entry boundary → key decisions and guards → state or I/O side effects → outcome), organized by system stage, not file by file.
2. **Two paths:** one normal scenario and one blocked, boundary or failure scenario, traced through the real code.
3. **Decisions without code:** express branching, guards and state changes as plain rules, small state tables or compact ASCII diagrams. No source excerpts unless asked.
4. **Scaling:** count loop nesting, scans, recursion, retained memory, lock scope, and DB or network calls per item. Give plain-text Big-O and what `n` counts; flag `O(n^2)` and N+1.
5. **Discrepancies:** note verified mismatches between runtime behavior and what comments, docs, commits or the PR claim.

## Step 3: Emit the Walkthrough

````markdown
## In plain words
<3 to 5 system-level sentences: what problem this flow handles, how data and control move, and what the caller or operator sees.>

## 1. Mental model
- **Before** (or the problem it solves): <1 to 2 sentences>
- **Now**: <1 to 2 sentences on how requests or state cross boundaries and what callers see>
- **Components involved**:
  - <component and its role> - `path/file.ext` (`symbolName`)

## 2. Runtime flow
*Normal case: `<scenario>` · Failure/boundary case: `<scenario>`*

```text
<compact ASCII flow of system stages, including the failure branch>
```

1. **<Stage name>** - `path/file.ext` (`symbolName`)
   - **What happens**: <components and data flows as subjects; define a mechanism on first use>
   - **Decision and next step**: <rule for valid vs. blocked input, and where control goes next>

*(4 to 8 stages from trigger to outcome.)*

## 3. Algorithm, scaling, and design
- **Decision rules or state flow**: <numbered rules, a small state table, or an ASCII diagram>
- **Scaling**: <Big-O over what `n` counts; memory; DB or network calls per request>
- **Why this design**: <the trade-off it accepts>
- **Claims vs. behavior**: Matches | Discrepancy: <verified difference - `path/file.ext` (`symbolName`)>

## 4. Where it can break
- **Fragile spots**: <inputs, timing windows, partial writes, caller assumptions or config combinations that misbehave>
- **How failures show up**: <status codes, error payloads, logs, metrics, retries, or "fails silently">

## 5. Check your understanding
- <2 or 3 "What happens when...?" questions with short system-level answers>
- *Ask about any stage or branch for the exact source lines or a line-by-line trace.*
````
