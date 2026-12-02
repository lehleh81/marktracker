# Mark Tracker

A static, framework-free PWA that photographs circled marks on paper, reads them with on-device
OCR (Tesseract.js) and writes them to Excel (SheetJS). See README.md for the user-facing guide.

## Layout
- `index.html`: markup plus all CSS (inline `<style>`, colours in `:root` variables). It loads CDN libraries and then `app.js`.
- `app.js`: all logic, split into `// ====` banner sections (roster, Excel import, colour detection,
  OCR, camera, mic, records, grading mode).
- `sw.js`: service worker. Bump `CACHE` (`mark-tracker-vN`) whenever a cached asset changes.
- `manifest.json`: PWA manifest. `_headers`: CSP and security headers for Netlify/Cloudflare Pages.

## Commands
There is no build, package.json, test suite or linter.
- Syntax check: `node --check app.js && node --check sw.js`
- Serve locally: `python3 -m http.server 8000` and open http://localhost:8000 (the camera needs localhost or HTTPS)

## Conventions
- Build DOM from imported or user data with `createElement` + `textContent`, never `innerHTML`.
- Store only the roster and records in localStorage. Imported workbooks stay in memory only.
- A new CDN origin must also be added to `_headers` CSP.
- Update README.md when behaviour a teacher would notice changes.

## Multi-agent workflow

Subagents live in `.claude/agents/`:

| Agent | Role | Edits files? |
|---|---|---|
| `planner` (opus) | Turns a request into a task plan, flags risks and parallel-safe tasks | No |
| `implementer` (sonnet) | Writes the code and README changes | **Yes, the only one** |
| `verifier` (haiku) | Syntax, id, CSP and SW-cache checks plus a local serve smoke test | No |
| `code-reviewer` (sonnet) | Reviews the diff for bugs and convention breaks | No |
| `security-auditor` (opus) | Audits XSS, CSP, CDN and privacy risks | No |

### Default pipeline (in sequence)
1. **planner**: skip it for one-line or single-function fixes.
2. **implementer**: works from the plan.
3. **verifier**: if it reports FAIL, send the failures back to implementer and verify again.
4. **code-reviewer**, plus **security-auditor** when the change touches file import, DOM rendering
   of data, localStorage, `_headers`, `sw.js`, CDN scripts or camera/mic permissions.
5. Send any blocker or major findings back to implementer, then run verifier and the reviewer again.
   Stop after 2 rounds and report the remaining issues to the user.

### Parallel vs sequential
- Run **in parallel**: code-reviewer and security-auditor (both read-only), and several
  implementer tasks only when the planner marked them parallel-safe (no shared files).
- Run **in sequence**: planner, then implementer, then verifier, then review. Never review code that hasn't passed the verifier.

### Rules
- Two agents must never edit the same file at the same time. `app.js` and `index.html` are each
  owned by one implementer task at a time.
- code-reviewer and security-auditor never edit code, not even trivial fixes. They report and implementer fixes.
- Only the main agent commits, pushes or opens PRs.
- Each agent returns its structured summary format, not raw logs. The main agent relays the summary to the user.
