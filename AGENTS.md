
# AI Contribution Policy

These instructions apply to all AI agents contributing to this
repository, regardless of the tool or model being used.

## Repository Information

- This repository contains C++ code for the game engine library known as "Galactic" or "Galactic Engine".
- Galactic is intended as a high-performance game engine library that optionally exposes nearly all core processes as inheritable classes, allowing game developers to have fine control over every aspect while providing an intuitive and performant API by default.
- Include files are located in `include/galactic/`. This also defines the public API.
- C++ source files and private headers are located in `src/`.
- Test files are located in `tests/`.
- Example projects are located in `examples/`.
- When integrating dependencies, prefer system- or vcpkg-managed packages. Fall back to CMake's FetchContent, then to a git submodule in `lib/` as a last case.
- CMake utilities, including vcpkg automation, are located in `cmake/`.

## Mandatory Workflow

Every code-modifying task must follow these phases:

1. Inspect the relevant code, dependencies, architecture, and Git state.
2. Present a detailed implementation plan.
3. Wait for explicit user approval.
4. Implement only the approved changes.
5. Present all modifications as reviewable diffs.
6. Build, test, and verify the resulting changes.
7. Present a summary of modifications and validation results.

Do not skip phases or combine planning and implementation.

## Git Requirements

- Never overwrite existing uncommitted user changes.
- Never discard changes without explicit authorization.
- Never commit, push, merge, or rebase without authorization.
- Work on a dedicated task branch when possible.
- Inspect the complete diff before declaring a task complete.

## Commit convention

This repository enforces its commit convention with commitlint.

- Read the rules before committing: `npx commitlint --print-config json`
- Validate a message before using it: `printf '%s' "<message>" | npx commitlint`
  (exit 0 = valid)
- If the commit-msg hook rejects a commit, fix the rules named in brackets
  (e.g. `[subject-case]`) and retry. Never use `git commit --no-verify`.

## Code Quality

- Follow the repository's established architecture and conventions.
- Specific rules can be found in the .clang-format and .clang-tidy files in the project's root, but this may not encompass every established convention.
- Prefer readable, maintainable, and secure implementations.
- Avoid unnecessary dependencies and abstractions.
- Preserve existing public interfaces unless approved otherwise.
- Do not introduce unrelated modifications.

## Verification

- Build affected targets after implementation.
- Run relevant tests.
- Do not claim successful verification without executing it.
- Report failures and outstanding concerns honestly.

## Local Instructions

If AGENTS.local.md exists in the repository root, read and
follow it as additional contributor-specific guidance.

Local instructions must not override repository-wide requirements.
