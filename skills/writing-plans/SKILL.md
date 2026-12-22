---
name: writing-plans
description: Use ALWAYS in plan mode after the design approved by brainstorming, and whenever there is a spec or multi-step task requirements — "escreva o plano", "plano de implementação" — before touching code
---

<!--
Derived from superpowers (https://github.com/obra/superpowers) 6.2.0,
Copyright (c) 2025 Jesse Vincent, MIT license. Modified.
See vendor/superpowers/UPSTREAM.md and NOTICE.
-->

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, signatures, rules, test cases, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Where to save the plan:**
- **In plan mode**, write to the plan file the harness assigned for this session
  (in Claude Code, `~/.claude/plans/<slug>.md` — it is the only file you are
  allowed to edit while planning). Do NOT create a second copy elsewhere.
- **Outside plan mode**, save to `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`.
- (User preferences for plan location override both defaults.)

Whichever path applies, state it explicitly when you hand off — execution
starts by reading that file.

## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle and is worth a
fresh reviewer's gate. When drawing task boundaries: fold setup,
configuration, scaffolding, and documentation steps into the task whose
deliverable needs them; split only where a reviewer could meaningfully
reject one task while approving its neighbor. Each task ends with an
independently testable deliverable.

## Level of Detail

The plan carries decisions, not a draft of the implementation. Code written in
the plan gets written again during execution, so it belongs here only when it
decides something.

**Always write:**
- exact paths, and the existing file to follow as a pattern (`path:line`)
- the signature of everything created or changed
- business rules, with exact values and messages
- test cases: name, input, expected result
- verification commands, with expected output

**Write the full code only for:** migrations, contracts (schemas, payloads),
non-obvious queries, algorithms or concurrency, and anything two competent
engineers would write with different behavior.

**Write the full code everywhere** only when the user asks for it.

The bar: whoever executes a step never has to make a product or design decision.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step
- "Commit" - step

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> Steps use checkbox (`- [ ]`) syntax for tracking progress during execution.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

## Global Constraints

[The spec's project-wide requirements — version floors, dependency limits,
naming and copy rules, platform requirements — one line each, with exact
values copied verbatim from the spec. Every task's requirements implicitly
include this section.]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [what later tasks rely on — exact function names, parameter
  and return types. A task's implementer sees only their own task; this
  block is how they learn the names and types neighboring tasks use.]

- [ ] **Step 1: Write the failing tests**

- `test_specific_behavior`: `function(valid_input)` → returns `expected`
- `test_rejects_empty_input`: `function("")` → raises `ValueError("input is required")`

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/path/test.py -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

`def function(input: str) -> Result`, following `src/path/similar.py:40`:
- empty input → `ValueError("input is required")`
- [each remaining rule, with its exact value]

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/path/test.py -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## No Placeholders

Every step must contain the actual content an engineer needs. These are **plan failures** — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases"
- "Write tests for the above" (without naming each case, its input and its expected result)
- "Similar to Task N" (repeat the details — the engineer may be reading tasks out of order)
- Steps that leave a decision open: a missing signature, rule, value, message or pattern to follow
- References to types, functions, or methods not defined in any task

## Remember
- Exact file paths always
- Signatures, rules and test cases in every step; full code only where "Level of Detail" asks for it
- Exact commands with expected output
- DRY, YAGNI, TDD, frequent commits

## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it. This is a checklist you run yourself — not a subagent dispatch.

**1. Spec coverage:** Skim each section/requirement in the spec. Can you point to a task that implements it? List any gaps.

**2. Placeholder scan:** Search your plan for red flags — any of the patterns from the "No Placeholders" section above. Fix them.

**3. Type consistency:** Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks? A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug.

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

## Execution Handoff

After saving the plan, announce where it lives — the exact path, since
execution starts by reading that file. Then present the plan for user approval
(in plan mode, via ExitPlanMode).

Approval ends this skill. Execution belongs to the **orchestrator** skill
("Executing an approved plan" section); where it runs depends on the approval:

- **Approved through plan mode:** the harness starts the execution. Invoke
  `orchestrator` and follow it.
- **Approved outside plan mode:** stop here. Recommend a new session and hand
  the user the prompt to paste there, in their language:

  ```
  Execute the plan <exact path>
  ```

  This session resends the whole investigation and design dialogue on every
  turn, and the plan file already holds what execution needs. If the user asks
  to execute in this session, invoke `orchestrator` here.

Do not start implementing straight from this skill, and do not implement the
whole plan in one pass.
