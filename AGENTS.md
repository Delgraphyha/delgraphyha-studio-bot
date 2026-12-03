# AGENTS.md — delgraphyha-studio-bot

No project-specific agent rules existed in this repository before this file. This is a PUBLIC repository — never commit .env, cookies.txt, API keys, or bot tokens; see README.md Security section.

## GLOBAL PROJECT SYNC & CONTINUITY POLICY (owner-authorized 2026-12-01)

Applies to every Delgraphyha repository and every AI agent working on it (ChatGPT, Claude, Codex, Tozi, and any future agent). This is a permanent, mandatory, organization-wide rule and supersedes nothing project-specific below it — it supplements existing rules in this file.

### Scope
- Identify the real GitHub identity of a local project by its `git remote` URL, never by folder name alone.
- Before trusting a local checkout, confirm its remote, branch, and how far it is ahead/behind the tracked upstream.

### Before starting any task
1. Run `git status` in the working repo.
2. Check `git remote -v` and the current branch.
3. Compare the local HEAD against the remote HEAD (fetch, do not merge/reset).
4. Identify any uncommitted changes.
5. Review differences without deleting or overwriting anything unreviewed.
6. Read the latest `AGENTS.md` rules before doing anything else.

### After finishing any task
1. Review and test the change.
2. Update anything in this repo that belongs in GitHub (code, scripts, non-secret configuration, content/story banks, prompts/templates, project rules, technical docs, workflows, tests, review/decision records, architecture notes, version/dev-status notes).
3. Commit and push.
4. Independently re-read the pushed file(s) from a fresh clone or fetch and confirm they match what was intended (Remote Verification).
5. Document the final state of the project.

**A task is not "fully done" until this sync is completed and verified.** Never report a repository as synced without a real, independent Remote Verification.

### What must stay synced
Source code, scripts, non-secret configuration, story/content banks, prompts and templates, project rules, technical docs, workflows, tests, review/decision records, information a future agent needs to continue the project, architecture changes, and version/development-status notes.

### Security — never commit without a security review first
API keys, passwords, tokens, credentials, secret `.env` files, personal data, private database dumps, session/login data, temp/cache files, and large generated binaries (video/audio). For any large or private data that must NOT live in GitHub, document its real path, structure, version, and a safe recovery method instead of the data itself.

### Handling divergence
- Never force-push. Never do a destructive hard reset. Never delete a local file or change without review.
- Always back up before resolving a divergence.
- Review differences and merge safely where possible.
- If there is an unresolved conflict, stop and report it to the owner — do not guess.
- Keep independent feature branches independent; never merge a feature branch into `main` without review and authorization.
- Keep public and private repositories strictly separated by what is allowed to be published.

### Continuity between AI agents
Every project must have, and keep up to date (not stale):
- **AGENTS.md** — the project's permanent, binding rules (this policy plus any project-specific rules already there).
- **RESUME.md** — real current status: what's done, what's left, the active branch, open problems, next steps.
- **README.md** — what the project is, its structure, and how to install/run it.

A new AI agent, with no access to prior chat history, must be able to continue the project correctly by reading these three files on GitHub alone. New projects must create these three files from their very first commit.

### Execution limits
This policy authorizes safe synchronization and documentation only. It is never, by itself, authorization to publish content, deploy, run paid TTS/rendering, spend API credits, or change operational settings — those still need their own explicit authorization.
