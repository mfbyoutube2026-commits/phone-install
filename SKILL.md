# phone-install — Skill

Install any public GitHub repo from your phone. No computer, no terminal.
Repo: https://github.com/mfbyoutube2026-commits/phone-install (public, MIT).

## What it is

`phone-install` is a public GitHub repo with one workflow,
**"Install a repo from your phone"**. You paste a repo link, a GitHub-hosted
cloud runner clones the repo, detects its stack, installs it, runs its tests
if it has any, and saves the installed code — plus a short report — on a
branch in the same repo. You watch the result on your phone.

It is an installer + tester + reporter. It is **not** hosting, and it does
not run code on your phone.

## When to use it

- You are on your phone and want to know: does this public repo install
  cleanly, and do its tests pass?
- You want a copy of a repo's code saved where you can browse or download
  it later from the GitHub app.
- You want a plain yes/no answer (installed or failed, and why) without
  opening a terminal.

## When NOT to use it

- You need the code to **run** on your phone (a live app, a server, a bot).
  The saved code is source files only — it does not execute anywhere.
- The repo is **private**. Only public repos are supported.
- The repo is not Node, Python, or a static site (see "Limits" below).
- You need the code deployed/hosted somewhere. That is a different job.

## How to run an install (GitHub mobile app)

Verified 6 Dec 2026 — the user triggered runs #4 and #5 from the GitHub
mobile app and both went green.

1. Open the **GitHub app** (signed in).
2. Search for `phone-install` and open
   `mfbyoutube2026-commits/phone-install`.
3. Open the **Actions** tab.
4. Tap the workflow **"Install a repo from your phone"**.
5. Tap **Run workflow**. If the button is missing, you are on an old app
   version — update the app, or trigger from github.com in a browser.
6. In the `repo_url` field paste a repo URL
   (e.g. `https://github.com/sindresorhus/is-plain-obj`) or just
   `owner/repo` (e.g. `sindresorhus/is-plain-obj`).
7. Tap **Run**. The run appears in the list — open it and wait.
   Typical times: static site ~10s, Python ~20s, Node ~40s.
   Runs time out after 20 minutes.
8. Read the **job summary** at the bottom of the run page:
   ✅ Installed or ❌ Failed, with the reason.

No token is needed for this path — the app uses your own GitHub login.

## What the workflow does

1. **Validates the input.** Only `owner/repo` format is accepted (letters,
   digits, `_ . -`). Anything else fails the run with a clear message.
2. **Clones** the repo (shallow clone, `--depth 1`).
3. **Detects the stack and installs:**
   - `package.json` → Node: `npm ci` (or `npm install` if there is no
     lockfile), then `npm test` if a test script exists.
   - `requirements.txt` / `pyproject.toml` / `setup.py` → Python:
     `pip install` (from requirements, or `pip install .`), then `pytest`
     if tests exist.
   - Only HTML/CSS/JS files → static site: nothing to install; the files
     are listed and checked.
   - None of the above → "unknown stack", the run fails loudly.
4. **Saves the code** (only if install + tests passed). The repo's files
   are pushed to a branch named `installed/<owner>-<repo>` in the
   `phone-install` repo — e.g. `installed/sindresorhus-is-plain-obj` —
   together with `INSTALL-REPORT.md`.
5. **Always writes a summary.** A run never passes silently: if clone,
   install, or a test fails, the run fails and says why.

## Finding the saved code

1. In the `phone-install` repo, switch branch to
   `installed/<owner>-<repo>` (branch picker in the app or on github.com).
   Example branches (live, verified 6 Dec 2026):
   - `installed/sindresorhus-is-plain-obj`
   - `installed/pallets-click`
   - `installed/EbookFoundation-free-programming-books`
2. Browse the files on that branch. On github.com you can download the
   whole branch as a ZIP (Code → Download ZIP).
3. Open `INSTALL-REPORT.md` on that branch — it is the receipt for the
   install.

### Reading INSTALL-REPORT.md

| Row | Meaning |
|---|---|
| Repo | The repo that was installed, `owner/repo`. |
| Stack | What was detected: Node (`package.json`), Python (`requirements.txt` / `pyproject.toml` / `setup.py`), or Static site (HTML/CSS/JS). |
| Install | What the install step did and whether it passed, e.g. "✅ npm install succeeded" or "❌ pip install failed". |
| Tests | What the test step did: "✅ npm test passed", "✅ pytest passed", "no test script found", "no tests found", or "not applicable (static site)". A repo with no tests is not a failure — the row says so. |
| Reinstall | The exact command to restore the dependencies that were **not** saved: `npm ci` / `npm install` for Node, `pip install -r requirements.txt` / `pip install .` for Python, "nothing to install" for a static site. |
| Saved | The branch the code was saved to, e.g. "✅ branch `installed/sindresorhus-is-plain-obj`". If this row says "not saved yet" or "save failed", the code is **not** on a branch — see Troubleshooting. |

The text under the table repeats the branch name and reminds you that
dependency folders are not saved — run the Reinstall command to get them
back on a machine that has a terminal.

## Honest limits

- **Saved code is source only.** Dependency folders are excluded:
  `node_modules`, `__pycache__`, `.venv`, `venv`, `.tox`,
  `.pytest_cache`, and the target repo's own `.github/workflows/` files.
  To actually run the code you still need a computer (or a cloud machine)
  and the Reinstall command from the report.
- **It does not run on your phone.** There is no hosted runtime. A saved
  branch is files, not a running app.
- **One branch per repo.** Re-installing the same repo force-overwrites
  its `installed/...` branch. Two runs of the same repo at the same time
  can overwrite each other — run one at a time.
- **Workflow files are excluded from saved branches.** GitHub's token
  cannot push `.github/workflows/` files, so they are left out on purpose.
  The saved code is otherwise complete.
- **Public repos only.** A private or non-existent repo fails at the
  clone step.
- **No secrets.** Never paste a token, password, or API key into the
  `repo_url` field. The input is only a repo URL.
- **Untrusted code runs in a sandbox.** The code runs on an ephemeral
  GitHub-hosted runner that is destroyed when the run ends — never on your
  phone. Only install repos you trust.
- **The GitHub app cannot do everything.** Browsing a branch and reading
  files works in the app; downloading a whole branch as a ZIP is easier
  on github.com in a browser.
- **Runs are free for public repos** (GitHub Actions free tier), but the
  repo owner pays nothing and there is no uptime promise — this is an MVP.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Run fails immediately at startup ("Startup failure" / "Invalid workflow file") | The workflow file on `main` is invalid (e.g. a bad permission scope was added). This happened 6 Dec 2026 with `workflows: write` — `workflows` is not a valid GitHub Actions permission scope. | Fix `.github/workflows/install.yml` on `main` and re-run. Do not add permission scopes that are not in GitHub's documented list (`contents`, `actions`, `checks`, `issues`, `pull-requests`, etc.). |
| "Saved: not saved yet" or "save failed — push rejected" in the report | The push of the saved branch was rejected. Known cause: the saved files included the target repo's `.github/workflows/` files, which the runner's token cannot push. | The workflow already excludes `.github/workflows/` from saved branches. If it still fails, open the run's log, read the push error, and check whether some other path is being rejected. |
| "clone failed — repo does not exist, is private, or the URL is wrong" | Typo in the URL, a private repo, or a deleted repo. | Check the URL on github.com first. Private repos are not supported. |
| "input must be a GitHub repo URL or owner/repo" | The input was not `owner/repo` (extra path, query string, or spaces). | Paste the plain repo URL or `owner/repo`. Remove trailing `/`, `.git`, and anything after the repo name. |
| "npm ci failed" / "pip install failed" | The repo itself has a broken install (dependency conflict, missing lockfile entry). | This is the repo's problem, not the workflow's. Try the repo's own install instructions on a computer. |
| "npm test failed" / "pytest failed" | The repo's own tests fail. | Same — the repo's problem. The report tells you the install worked but the tests did not. |
| "unknown stack" | No `package.json`, no Python requirements/`pyproject.toml`/`setup.py`, no HTML files. | The repo type is not supported yet (e.g. Go, Rust, PHP, Docker-only). Do not force it — the run failing loudly is the correct result. |
| Run is green but the branch is missing | The run you looked at is an old one (before branch-save existed), or the save step warned instead of failing. | Open the run's summary and check the "Saved" row. If it names a branch, open that exact branch name. Branches are `installed/<owner>-<repo>` with `/` replaced by `-`. |
| "Run workflow" button missing in the app | Old app version, or you opened the repo on the web instead of the app. | Update the GitHub app, or use github.com in a browser (Actions → Run workflow). |

## Repo links

- Repo: https://github.com/mfbyoutube2026-commits/phone-install
- Workflow: `.github/workflows/install.yml` (the whole engine — one file)
- Website (draft): `website/` next to this skill — paste a URL, trigger the
  same workflow from a page (needs a token; see the page's instructions).
- License: MIT.
