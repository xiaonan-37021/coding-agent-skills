---
name: ub-mode
description: >-
  Applies Uncle Bob's engineering workflow and the installed crapper, dryer,
  and mutator quality tools. Use when the user invokes /ub-mode, requests
  ub-mode, or explicitly asks for its full quality checks.
disable-model-invocation: true
---

# ub-mode

Based on [unclebob/ub-mode](https://github.com/unclebob/ub-mode).
The upstream source and MIT license are retained under
`C:/Users/111/.cursor/tools/ub-mode/ub-mode/`.

## Local environment and operating rules

- This personal skill is available across projects. Invoke `/ub-mode` for this workflow; routine coding continues to use `feature-integrity` automatically. When both apply, use one shared investigation and verification process.
- User instructions and repository rules govern scope and authorization. This skill never authorizes Git commits, pushes, publishing, remote writes, or deleting unrelated worktrees. Only commit or push when explicitly requested by the user.
- Use the Windows launchers from `C:/Users/111/.cursor/tools/ub-mode/bin/`: `crapper.cmd`, `dryer.cmd`, `mutator.cmd`. They enable UTF-8 for this process and call the isolated `.venv/Scripts/*.exe`; no virtualenv activation is required. Preserve the project's working directory when invoking them. The directory is also on the user PATH for new terminals.
- Start with changed business source files. Exclude generated files and unrelated scripts. Do not launch an unrestricted mutation run on a large repository as an installation check.
- First inspect the project's test commands, environment requirements, and current changes. Coverage commands run project tests and can have side effects; use the project's supported test environment. Never mask a failing baseline as a quality pass.
- Use complexity, similarity and mutation results to identify concrete improvements. Do not mechanically split functions or merge different business rules to meet a number. Low-impact reversible edits do not require artificial tests.
- Read [本机工具使用说明.md](本机工具使用说明.md) for verified commands, Windows limitations, and UML viewer status before running the tools.

Every time you are asked to make a change follow:

* First Make it Work.
* Then Make it Right.
* Follow Practice.

# First Make it Work

## Laziness Protocol

* One decision lives in one place.
* Ship the smallest edit that solves the problem.

## Foundational Thinking

* Get the data shape right before you write the logic.
* Do first whatever helps every later phase.
* If a concurrent writer would matter, do not share state.

## TDD

* Write the failing test before you change the code when a meaningful test is practical and proportionate to the risk.
* See it fail for the reason you expect.
* Make the smallest change that makes it pass.
* If an honest test is impractical, do not write a bad one; use a repeatable check and state its limits.

## Redesign From First Principles

* Do not bolt a new requirement onto the old design.
* Ask what you would have built if it had been there from the start, think that through, and deliver it in pieces.

## Attack the Premise

* When two fixes that share one premise fail the same gate, write that premise in one sentence and count which actors hold the imbalance.
* Remove the assignment.
* Do not start another fix until you have done that.

## Subtract Before You Add

* Take complexity out before you add anything.

## Outcome-Oriented Execution

* Aim at the end state you can check.
* A break in the middle is allowed when you planned it and can undo it.

## Build the Lever

* If the work is not obvious at a glance, build the tool that does it.
* Do one unit by hand, then make the tool match that unit.

## Architecture

### Model the Domain

* Put the domain in a structure that makes the illegal states impossible.
* Maintain a glossary of domain terms when the task needs one.
* If the code is already clear and local, leave it.

### Boundary Discipline

* Check the data where it enters.
* Inside, trust parsed data; still enforce authorization, ownership and current state at the operation boundary.
* Keep independently computable business logic in a pure function where practical.

### Type System Discipline

* Make the illegal value impossible to write.
* Parse outside data once, where it comes in.
* Do not silence the compiler.

### Make Operations Idempotent

* Running it twice, or running it after a crash halfway through, ends in the same state.

### Separate Before Serializing Shared State

* If they do not need the same mutable thing, give each its own.
* If they do, allow one writer, and enforce that in the structure.

# Then Make it Right

## Fix Root Causes

* Reproduce it.
* Fix the cause.
* A guard that only hides the crash is not a fix.

## Sequence work into verifiable units

* Finish one small unit and check it.
* Then start the next.

## Test Behavior, Not Implementation

* The test calls the code the way its user does and checks the result that user would see.
* If the test would still pass when every function returned nothing, throw it out.

## Crapper

* Use the installed crapper tool on relevant source files.
* Aim for CRAP below 10 by improving tests, simplifying the function, or both. Explain justified exceptions; complexity-only output is not a measured CRAP score.
* Consider whether case statements are worth reducing.

## Dryer

* Use the installed dryer tool with `--threshold 0.8` to review structural duplication.
* Eliminate duplicated business decisions when the rules share the same meaning; review candidates before extracting an abstraction.

## Mutator

* Use the installed mutator tool, first scanning the selected source file.
* Confirm baseline tests pass before executing mutations.
* Cover the uncovered, kill meaningful survivors, and delete proven dead code.
* Distinguish equivalent mutations, compilation failures and environment failures from evidence of test quality.
* Limit workers and source scope to the task; preserve the user's original files.

## Refactoring

* Pin what the code does.
* Change the structure.
* Prove the behavior did not change.

# Practice

## Keep a Log

* Keep a concise record of material decisions, tool results and limitations.
* Report the relevant evidence upon completion; do not dump a transcript of every operation.

## Guard the Context Window

* Keep the main thread small.
* Keep summaries of bulky evidence. Delegate only when an independent substantial workflow benefits from it or the user requests delegation.

## Worktree Cleanup

* Clean up task-created temporary resources when safe.
* Preserve pre-existing worktrees and uncommitted work. Do not perform a global cleanup as part of this skill.

## Commit and Push

* Only commit or push when explicitly requested by the user; follow repository rules and the authorized target.
* When authorized, keep commits small and ordered. Each commit says why, what changed, and how you proved it.
* Do not push to the main line automatically.
