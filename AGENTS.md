# PSS:NICU: brief for AI agents

A Thai console where NICU staff record parents' stress (Parental Stressor Scale: NICU) and follow an intervention
protocol. `docs/app-walkthrough.md` explains the app; `SECURITY_CHECKLIST.md` is the release gate.
Where they describe `deploy.ps1` as the way to release, this file wins.

## Guardrails

- **This repo is public, and GitHub Pages serves `main`**, so a merge goes live at once. Open a PR; only Pp says
  merge.
- **Do not run `deploy.ps1`.** It commits and pushes the current branch, and it still names `index_spr.html`,
  which no longer exists.
- **Every file here is readable by anyone.** No secret, patient detail, staff e-mail or internal document code
  in code, comments or commit messages.
- **`window.PSS_DEV_MODE` and `PSS_DEV_AUTO_LOGIN` never reach a commit.** They skip sign-in and are for local use only.
- **Questions, scoring, severity thresholds, alert rules and recommendations** change only with Pp's yes, wherever
  they live: `data.jsx`, `PSS_TWEAK_DEFAULTS` in `index.html`, the totals in `screens.jsx`, the alerts in
  `app.jsx` and `screens.jsx`.
- **The hospital backends are not in this repo.** `gas/` holds the sign-in gateway only. Apps Script deploys
  separately, when Pp says.
- **Never sign in to test.** The committed `index.html` points at the live gateway. Use dev mode (check 2 below).

## Layout

There is no build step and no `package.json`: Babel runs the `.jsx` files in the browser. They load in this order
and share globals, with no imports: `data.jsx`, `components.jsx`, `screens.jsx`, `tweaks-panel.jsx`, `app.jsx`. A
renamed function can break a later file with no error until the page opens.

## Checks that make a change done

1. The static checks CI runs:

   ```bash
   npm install --no-save --no-package-lock @babel/parser@7
   node tools/ci-verify.cjs
   ```

   They parse the files and check links between them. They do not test behaviour.
   A new file is skipped until `git add`.
   `node_modules/` is not gitignored here: delete it before committing.
2. In your local `index.html` set `window.PSS_DEV_MODE = true` and `window.PSS_DEV_AUTO_LOGIN = 'KCMH'`, before the
   app scripts load. This opens the app on sample families and skips the Apps Script calls. Serve the folder
   (`python -m http.server 8000 --bind 127.0.0.1`) and open the changed screen in a new private window: no console errors. Then take both
   lines out and confirm `git diff index.html` shows neither.
3. Go through the rounds of `SECURITY_CHECKLIST.md` that the change touches.
