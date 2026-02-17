# Reusable Commit Message Prompt

Purpose
-------
A short, reusable prompt to generate clear, consistent Git commit messages from a concise description of the change. Store this in a shared repo for team use.

Prompt (use with ChatGPT or Copilot chat):
```
You are a professional software engineer. Given the following short description of a change, generate a concise, conventional commit-style message (type: scope: short summary) plus a 1-2 sentence body describing the intent and any important context. Keep the subject line ≤ 72 characters and use present tense.

Description:
"<PASTE_CHANGE_DESCRIPTION_HERE>"

Output format:
Subject: <type>(<scope>): <short summary>

Body: <one to two sentences explaining why and any important details>

Examples:
Input: "add volunteer signup form and backend tracker"
Output:
Subject: feat(signup): add volunteer signup form and tracker

Body: Adds a signup form and lightweight tracker service to capture volunteer registrations and simplify event management. Includes validations and basic analytics events.

Input: "fix race condition in ticket merge script"
Output:
Subject: fix(cli): prevent race condition in merge script

Body: Ensures atomic operations when merging branches to avoid duplicate merges under concurrent runs.
```

Usage Notes
-----------
- Keep the input description focused (1-2 short sentences). Include scope (module or area) when available to get a better subject line.
- Use this prompt when authoring commits or generating draft messages for PRs.
- Review generated messages before committing to ensure accuracy and to add any required ticket/issue IDs.

Storage & Sharing
-----------------
- Save this file to `prompts/commit_prompt.md` in the team knowledge repo.
- Encourage team members to copy the prompt into their Copilot/AI snippet manager for quick reuse.

Caveats
-------
- AI-generated messages are suggestions; always verify content for sensitive or inaccurate wording.
- For security-sensitive changes (credentials, secrets), follow the organization's commit rules and do not include secrets in prompts.

Suggested next steps
--------------------
1. Publish this file to the team knowledge base or `prompts/` folder in the repo.
2. Add 1-2 more prompts (PR description template, test generation prompt) to make a small starter library.
3. Run a 30-minute demo showcasing prompt use during PR creation and commit drafting.
