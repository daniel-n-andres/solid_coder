---
name: review
description: Review code against SOLID, DRY, KISS, YAGNI, Law of Demeter, Clean Code and design patterns, then apply the fixes directly.
argument-hint: "[path ... | git-range]  (default: uncommitted changes)"
disable-model-invocation: true
allowed-tools: Read, Grep, Glob
---

# SOLID review and fix

Review the requested code for design-principle violations and fix them directly in the working tree. The text the user typed after the command is the scope.

## 1. Determine the scope

- If the scope names files or directories that exist, review those.
- Otherwise, if it is a git commit range or a single commit or branch name, review the files changed there.
- If no scope was given, review the uncommitted changes: the tracked files changed since the last commit plus the untracked files that git does not ignore. In a repository without commits, use only the untracked files. If there is nothing to review or the folder is not a git repository, ask the user which path to review and stop.

Keep only source-code files. State the resolved scope in one line.

## 2. Get the findings

Load the `solid-coding` skill of this plugin first. Its loader names the skill's base directory; the principle and pattern guides are in the `references` folder inside it.

Then hand the analysis to the `solid-coder:solid-reviewer` agent with a task message containing:
- the resolved list of files or the commit range,
- the full path of that `references` folder,
- for a scope made of changes, the instruction to focus on the changed lines and their immediate design context.

For a large scope (more than about 25 files), split it into groups by directory and hand each group to its own reviewer in parallel.

## 3. Apply the fixes

Before editing, check which files have uncommitted changes. If any file in scope has uncommitted changes that are not part of this review's scope, mention it.

Apply the findings directly, highest severity first:
- Make behaviour-preserving refactorings only. Do not change public APIs used outside the scope unless the finding requires it; if it does, update every call site found with Grep.
- Follow the project's existing conventions and formatter.
- Skip a finding if applying it would require a design decision only the user can make (for example, choosing between two architectures) or touching code outside the repository; list it under "Not applied" with the reason.
- Skip findings you verify to be wrong; list them under "Not applied" as well.

## 4. Verify

Find out how the project runs its tests and builds, from its build and package configuration. Run the relevant tests or build. If they fail because of the refactoring, fix or revert that specific change. If no tests exist, say so.

## 5. Report

Reply with:
- **Scope**: what was reviewed.
- **Applied**: one line per fix — `path:line` · principle · what changed.
- **Not applied**: one line per skipped finding with the reason.
- **Verification**: what was run and its result (pass/fail with failing output), or that no tests exist.

Do not commit.
