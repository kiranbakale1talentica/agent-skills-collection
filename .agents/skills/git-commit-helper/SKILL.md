---
name: git-commit-helper
description: Generates a Conventional Commits message (type, title, optional body) from the staged git diff. Use when the user asks for a commit message, wants to "write a commit", "describe my changes", or is about to run git commit, or when they paste a git diff and ask what to call it.
compatibility: Requires git and a repository with staged changes, unless a diff is pasted in the conversation.
---

# Git Commit Helper

Turn staged changes into one conventional commit message, in a fixed output format.

## Workflow

Follow these steps in order.

### 1. Get the changes

Run:

```bash
git diff --staged --stat
git diff --staged
```

- If the user pasted a diff in the conversation, use that instead of running git.
- If the staged diff is empty, stop and say: "No staged changes found. Stage files with `git add` first." Do not describe unstaged changes unless the user asks.
- If the diff is very large (over ~1,000 lines), read the `--stat` output first, then read the diffs of the files that carry the core change. Skip lockfiles and generated files.

### 2. Find the primary change

Decide which file(s) hold the primary change and what behaviour it changes for a user or caller. Base the message on that. Supporting edits (tests for the new code, a docs line, an import) do not change the type.

### 3. Pick exactly one type

| Type | Use when the primary change... |
|------|-------------------------------|
| `feat` | adds a new capability or behaviour visible to users or callers |
| `fix` | corrects wrong behaviour, a crash, or an incorrect result |
| `perf` | makes existing behaviour faster or cheaper, without changing results |
| `refactor` | restructures code with no behaviour change (rename, extract, move) |
| `test` | only adds or changes tests |
| `docs` | only changes documentation, comments, or READMEs |
| `ci` | changes CI/CD pipeline config (`.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, etc.) |
| `chore` | maintenance with no production code change: dependency bumps, tooling, `.gitignore`, build config |

Decide the type in this order:

1. Take the type of the primary change only. Unrelated secondary changes never set the type.
2. If a rule in **Gotchas** below covers the primary change, use it.
3. Only if the primary change still fits more than one row, use the first match in this order:
   `fix` > `feat` > `perf` > `refactor` > `test` > `docs` > `ci` > `chore`.

Only these eight types are allowed. Never output `style`, `build`, `update`, or any other type.

### 4. Write the title

Format: `<type>: <summary>` or `<type>(<scope>): <summary>`

Rules:

- **Imperative mood**: write it as a command. Test: "If applied, this commit will ___" must read correctly.
  - Correct: `add`, `fix`, `remove`, `handle`, `prevent`
  - Wrong: `added`, `adds`, `adding`, `fixed`, `fixes`
- **Be specific**: describe the effect, not the file. `fix: prevent duplicate charges on payment retry` beats `fix: update payment_service.py`. Never use vague phrases such as "fix the bug", "update code", "minor change", "misc fixes", "improvements", "changes", or "wip".
- **Length**: the full title, including the type prefix, must be **72 characters or fewer**.
- **No trailing period**.
- Lowercase the first word after the colon (unless it is a proper noun or code identifier).
- Add a scope only when the change clearly sits in one module or area (e.g. `auth`, `api`, `parser`). Leave it out if unsure.

### 5. Decide on a body

Include a body when any of these is true:

- the reason for the change is not obvious from the title
- the change touches several distinct areas
- there is a side effect, migration step, or breaking change the reviewer must know

Otherwise, omit it and write `(none)`.

Body rules:

- Explain **what** and **why**, not a line-by-line list of edits.
- State only what the diff shows. Do not invent a reason or a link to other files you did not read. If the reason is unknown, describe the effect instead.
- Use short `-` bullet points or 1 to 3 short sentences.
- Wrap lines at 72 characters. Indent a wrapped bullet's continuation line by 2 spaces.
- Use imperative mood for bullets too.

### 6. Validate before output

Check every item. If one fails, fix the message and check again.

- [ ] Type is one of: feat, fix, perf, refactor, test, docs, ci, chore
- [ ] Title starts with `<type>:` or `<type>(<scope>):`
- [ ] Title is 72 characters or fewer (count them)
- [ ] Title uses imperative mood
- [ ] Title has no vague wording
- [ ] Title does not end with a period
- [ ] Body is `(none)` or explains what and why

## Output format

Output exactly this structure inside one fenced code block, and nothing else (no preamble, no closing notes). One exception: if the staged changes mix clearly unrelated work, write the message for the primary change, then add this line after the block, filling in the other change:

`Note: staged changes also include <other change>; consider committing it separately.`

```
TYPE: <detected_type>

TITLE:
<commit_title>

BODY:
<optional_body or (none)>
```

Do not run `git commit` yourself unless the user explicitly asks you to.

## Gotchas

- **Tests added with a fix are still `fix`**. The test is supporting work.
- **New tests for existing, untouched code are `test`**, not `feat`.
- **A dependency bump in `package.json`, `requirements.txt`, `go.mod`, etc. is `chore`**, unless it was made to fix a specific bug (then `fix`).
- **Editing a workflow file under `.github/workflows/` is `ci`**, even if it looks like a build tweak.
- **Changing only code comments or docstrings is `docs`**, not `refactor`.
- **Agent instruction files (`SKILL.md`, prompts, rules files) are product, not docs**. Adding a new skill is `feat`. Correcting a wrong instruction is `fix`. Only edits to READMEs or guides *about* them are `docs`.
- **Renaming or moving code with no behaviour change is `refactor`**, even if many files change.
- **A faster algorithm that also changes output is `fix` or `feat`**, not `perf`. `perf` means same results, less time or memory.
- **`git diff --staged` shows nothing for files that were only edited, not added**. Do not fall back to `git diff` silently; tell the user to stage first.

## Examples

### Good example 1: feature with body

Diff summary: adds a retry loop with exponential backoff around the payment gateway call in `payments/client.py`, plus tests.

```
TYPE: feat

TITLE:
feat(payments): add retry handling for payment failures

BODY:
- Retry gateway calls up to 3 times with exponential backoff
- Retry only on timeouts and 5xx responses to avoid double charges
```

Why it is good: correct type, scope is clear, imperative ("add"), specific, 55 characters, no period, body explains why only some errors are retried.

### Good example 2: bug fix without body

Diff summary: changes `<=` to `<` in a pagination loop that returned one duplicate item at the end of each page.

```
TYPE: fix

TITLE:
fix: prevent duplicate last item in paginated results

BODY:
(none)
```

Why it is good: names the user-visible bug, imperative, short, and the one-line change needs no body.

### Bad example 1: vague and past tense

```
TYPE: fix

TITLE:
fix: fixed the bug.

BODY:
(none)
```

What is wrong:
- "fixed" is past tense; use "fix" or another imperative verb
- "the bug" says nothing about which bug
- ends with a period

Corrected title: `fix: handle null user id in session lookup`

### Bad example 2: wrong type, too long, unsupported format

```
TYPE: update

TITLE:
Updated the CI pipeline configuration and also bumped some of the dependencies in the project.

BODY:
Changed files: .github/workflows/build.yml, package.json, package-lock.json
```

What is wrong:
- `update` is not a supported type
- past tense ("Updated"), capitalised, ends with a period
- 94 characters, over the 72 limit
- mixes two unrelated changes; the body lists files instead of explaining why

Corrected (split into two commits, suggest this to the user):

```
TYPE: ci

TITLE:
ci: cache npm dependencies in build workflow

BODY:
(none)
```

```
TYPE: chore

TITLE:
chore: bump express to 4.21.0

BODY:
(none)
```
