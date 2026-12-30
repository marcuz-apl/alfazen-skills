---
name: versioning-prefixed
description: Prefix Git commit subjects with v{VERSION} only, using a plain m.n.p VERSION file. Use when a project wants feature/fix patch bumps and a visible version prefix without any build number or Alfazen-Build trailer.
---

# Prefixed versioning

Use this policy when the project wants subjects such as:

```text
v0.1.1 feat: add well import
```

with **no** build number in the subject and **no** `Alfazen-Build:` trailer.

This is a deliberate variation from `versioning-classic`: the subject no longer starts with a Conventional Commit type. Standard commitlint or release tooling may need a custom parser. Do not apply this skill to a repository that requires unmodified Conventional Commit subjects.

## Contract

- Keep a tracked root `VERSION` containing only `m.n.p`, with unbounded nonnegative `m` and single-digit `n`/`p` (`0`–`9`) using base-10 rollover (`0.1.9` → `0.2.0`, `0.9.9` → `1.0.0`). Preserve an existing value; initialize from the user's requested value when absent.
- For each `feat` and `fix` commit, increment `p` exactly once (rolling over `n` and `m` at `9`) and stage `VERSION` in that commit. For `perf`, `docs`, `chore`, `style`, `refactor`, and `test` commits, leave `VERSION` unchanged.
- Prefix the first commit subject with `v<m.n.p> `, followed by the original type and text. The subject must never contain a build number, and commits must not append an `Alfazen-Build:` trailer. Strip one existing matching version or connected version/build prefix before stamping, so amend, cherry-pick, and migration do not duplicate prefixes. Preserve the commit body and unrelated trailers.
- Validate a commit's staged `VERSION` against `HEAD:VERSION`, ignoring the prefix when reading the commit type. A local hook helps prevent mistakes but can be bypassed; use CI or server enforcement only if requested.

## Apply to a repository

Inspect its current history, hook path, version rules, and documentation first. Adapt its existing version helper and `prepare-commit-msg` hook when present; avoid installing competing hooks or replacing unrelated hook behavior. Keep hook files executable and use LF line endings. Document the policy and any required `git config core.hooksPath .githooks` setup.

Check a normal commit (leaves `VERSION` unchanged, no trailer), a `feat`/`fix` without a bump (must fail), a `feat`/`fix` with a bump (passes), and repeated stamping of an already prefixed message (no duplicate prefix). Rewrite published history only when the user explicitly requests it.
