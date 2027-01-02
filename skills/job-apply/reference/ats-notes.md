# ATS and site notes

Add what each run teaches. Keep it factual (what the form did), no personal data.

## LinkedIn
- Logged-out view shows a sign-in wall; the shared browser must be logged in by the user.
- "Apply" (not "Easy Apply") = external. The link goes through `linkedin.com/safety/go` to the company site and often opens a new tab.
- Easy Apply is a native `<dialog>`. Read only that element (e.g. targeted `browser_evaluate`); a full page snapshot is about 73 KB.

## Playwright MCP
- `browser_file_upload` only accepts paths under `assets/upload/`: the browser server mounts `assets/upload/` read-only at the same absolute path (`<repo root>/assets/upload/...`).
- The upload input is hidden behind a button: click the button to open the file chooser, then upload.
