# job-apply-agent

Give the agent a job posting URL; it opens it, follows the Apply link, fills the form from your profile and CV in a
shared browser you can watch, and stops so you can review. It clicks Submit only if you tell it to.

## Pieces
- **Skill** `skills/job-apply`: instructions for a Claude agent (Claude Code, e.g. in Orca).
- **Browser**: any streamed Chromium + Playwright MCP exposing `mcp__playwright__*` tools, with `assets/upload/` mounted read-only at the same absolute path (`<repo root>/assets/upload/`). Its URL goes in `browser_url` (profile.yaml) or env `BROWSER_URL`.
- **Assets** (private, gitignored): `assets/profile.yaml`, `assets/upload/resume.pdf`, `assets/upload/profile.jpg`.
- **Tracker** (private, gitignored): `applications/log.md`, `events.md`, `jd/`. Format: `skills/job-apply/reference/tracker.md`.

## Setup
1. `cp assets/profile.example.yaml assets/profile.yaml` and fill it in. Delete any example line you do not want answered.
2. Put your CV and (if forms want it) photo in `assets/upload/`.
3. Log in to LinkedIn once in the streamed browser (it keeps the session).
4. In the main checkout (the one holding `assets/` and `applications/`), install the skill:
   `mkdir -p ~/.claude/skills && ln -sfn "$PWD/skills/job-apply" ~/.claude/skills/job-apply`
5. In the same checkout, register the browser tools. The server must be named `playwright`:
   `claude mcp add --scope local --transport http playwright <mcp-url>`
6. Start a new Claude session in that checkout. Git worktrees do not contain the private files, so never link the
   skill from a worktree.

### MCP server in a container, agent on the host
A Playwright MCP container started with `--allowed-hosts playwright-mcp:8931` only answers to that name. From the
host, use the container's address (see your browser stack's compose file) and send the name:

```sh
claude mcp add --scope local --transport http playwright http://<container-ip>:8931/mcp --header "Host: playwright-mcp:8931"
```

If `claude` is not on your `PATH`, use the full path of the Claude Code binary. The MCP server has no password: anyone
who can reach it controls the logged-in browser.

## Use
Tell the Claude agent: "apply to https://www.linkedin.com/jobs/view/<id>/". It reports the job, fills the form, and lists what it
could not answer. It attempts any CAPTCHA (max 2 retries, then asks you). You check the form at the browser URL and submit, or tell the agent to. It fills mandatory fields only.
When a site requires an account to apply, it may create one with `account_email` and keeps the password in
`applications/accounts.md`. It does this on its own only on the employer's domain or a known job system (Greenhouse,
Lever, Workday, Ashby, SmartRecruiters, LinkedIn; exact hosts in the skill). On any other site it asks you first.

## Status
v0.1 was run with Hermes. With Claude Code only opening a public page has been tested, not a form or an upload.
Under Hermes: verified on LinkedIn to an external custom form (a company's custom form). Greenhouse, Lever, Workday and LinkedIn Easy Apply are untested here.
