# phone-install

**Install any GitHub repo from your phone — paste a link, the cloud installs + tests it. No computer, no terminal.**

🌐 **Try it on the web: https://phone-install.pages.dev/** — paste a repo link and install it from your browser (a small token is needed to trigger from the web; no token is needed from the GitHub app). No account, no server, no cost.

Desktop users already do this: they tell an AI coding agent a repo name and it downloads + installs it in the cloud. Mobile users had no way to do that — every cloud tool wanted a computer or a terminal. This repo is that way, for your phone.

## How it works

1. Open this repo in the **GitHub mobile app** (or on github.com).
2. Go to the **Actions** tab → workflow **"Install a repo from your phone"** → **Run workflow**.
3. Paste a GitHub repo URL (or `owner/repo`) into the `repo_url` field and run it.
4. A cloud runner clones the repo, detects its stack, installs it, and runs its tests if it has any.
5. You get a clear summary: **✅ Installed** or **❌ Failed (and why)** — plus what to do next.

Or skip the app: paste the link on **https://phone-install.pages.dev/** instead — same workflow, same result.

## What it does

| Repo type | What happens |
|---|---|
| Node (`package.json`) | `npm ci` (or `npm install`), then `npm test` if a test script exists |
| Python (`requirements.txt` / `pyproject.toml`) | `pip install`, then `pytest` if tests exist |
| Static site (HTML/CSS/JS only) | No install step — files are listed and checked |
| Anything else | Clear "unknown stack" message — the run fails loudly, never silently green |

Every run ends with a job summary: repo, detected stack, install result, test result (or "no tests found"), and the next step.

## Where does the installed code go?

A successful run does **not** vanish with the runner. The installed code is saved on a branch in THIS repo named `installed/<owner>-<repo>` — for example `installed/sindresorhus-is-plain-obj` — together with an `INSTALL-REPORT.md` that records what was installed and whether the tests passed.

Open this repo in the GitHub app → switch branch to `installed/...` → browse the files, or download them as a ZIP from github.com. Dependency folders (like `node_modules`) are NOT saved — reinstall them with the command in `INSTALL-REPORT.md`.

## What it does NOT do

- **No hosting.** It installs + tests a repo, saves the code on a branch, and reports back. It does not deploy or host anything for you, and it does not keep a live server running — the saved branch is files, not a running app.
- **Public repos only (for now).** Private repos need a token — not supported yet.
- **No secrets.** Never put tokens, passwords, or API keys in the workflow input. The input is only a repo URL.
- **No silent green ticks.** If clone, install, or test fails, the run fails and says why.

## Security

Any repo's code is untrusted code. It only ever runs on an **ephemeral GitHub-hosted runner** that is destroyed when the run ends — never on your phone, never on a server you own. Only install repos you trust.

## Status

Live and tested. 21 workflow runs so far (v1 3/3, v2 branch-save 3/3, user self-tests included) — install, test, and branch-save all verified, including triggers from the GitHub mobile app and from the website. A `SKILL.md` (same flow from a chat) is in this repo, and the website is live at https://phone-install.pages.dev/.

## License

MIT — see [LICENSE](LICENSE).
