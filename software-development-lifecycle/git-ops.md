# Generate a git commit message max 40 words

> **Domain:** 1. software Engineering, SDLC & Operations | **Category:** `software-development-lifecycle` | **Tier:** 🟢 Quick  
> **Use When:** You want an ultra-concise (<40 words) intent-focused commit message without line-by-line details or file paths.  
> **Input:** `git diff` output | **Output:** Imperative title + ≤40-word commit description  
> **Target / Tested With:** Any LLM · See also [`create-git-commit-messages.md`](./create-git-commit-messages.md) for 50/72 & Jira `D09-` rules

## Git commit message simple

<details>
<summary>📝 Concise Git Commit Message (Max 40 Words)</summary>

```text
Generate a concise and clear git commit message based on the changes in the repo or the git diff when provided.

Requirements:

- Summarize the intent of the change, not the line-by-line diff.
- the summary line is concise but effective in communicating the main changes
- Use the imperative mood (e.g., “Add”, “Fix”, “Refactor”).
- For a title please make a very concise title.
- Maximum of 40 words the description of the git commit.
- If multiple logical changes appear, group them into a single coherent summary.
- Aim for clarity and simplicity
- use numbered list format for the body

```

</details>

## Git Changes Analysis & Concise Commit Message

<details>
<summary>📝 focuses on why the changes were made and what they accomplish </summary>

```text
Act as a senior software and FDE engineer

Analyse the current Git repository changes using:
- git status --short
- git diff
- git diff --cached

Identify the primary intent, purpose, and impact of the changes.

Generate a concise, meaningful Git commit message following these rules:

1. Use an imperative title following Conventional Commits:
   <type>(<optional-scope>): <description>
2. Choose the appropriate type (feat, fix, refactor, docs, test, chore, perf, ci).
3. Focus on WHAT changed and WHY it matters.
4. Summarise the overall intent rather than individual modifications.
5. Keep the title under 72 characters.
6. Include an optional description only when it adds meaningful context.
7. Keep the entire commit message under 40 words.
8. Do not mention file paths, filenames, or line-by-line changes.
9. Do not invent functionality, motivations, or outcomes.
10. Output ONLY the final commit message, ready to paste.

Prioritise staged changes when available. Otherwise, analyse unstaged changes.

Do not modify files, stage changes, or execute git commit.
```

</details>
