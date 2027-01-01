# Kiro prompt — Iris pink lilies (locked v4)

Copy everything below the line into Kiro, opened on the local folder
`/Users/julius/project/christmas/iris-lilies`.
Before running it, download `iris-lilies-locked.zip` so it is in
`~/Downloads/iris-lilies-locked.zip`.

---

You are installing a LOCKED, finished website. Do not redesign it, do not
reword anything, do not change the song, colors, material words, or layout.
Your job is only: connect GitHub, install the zip, verify, preview, commit,
push, and report. Work step by step in order and show me the output of each
verification command. If any step fails or anything does not match what is
described below, STOP and report exactly what you see instead of improvising.

Context:
- Local directory: /Users/julius/project/christmas/iris-lilies
- GitHub repo (already created, empty): https://github.com/sojujuu/iris-lilies
- Zip to install: ~/Downloads/iris-lilies-locked.zip
- Live URL after deployment: https://sojujuu.github.io/iris-lilies/

STEP 1 — Connect this local folder to GitHub FIRST, before installing anything.
Run these in the local directory and show me the output:
  pwd
  ls -la
  git status
- The pwd must be /Users/julius/project/christmas/iris-lilies. If it is not,
  stop and tell me.
- If git status says "not a git repository", run:
    git init -b main
    git remote add origin https://github.com/sojujuu/iris-lilies.git
- If it is already a git repository, do NOT re-init. Run `git remote -v`:
  - if there is no origin, add it with the URL above;
  - if origin points somewhere else, STOP and show me, do not change it.
- Then run `git remote -v` and confirm origin fetch/push both show
  https://github.com/sojujuu/iris-lilies.git
- The remote repo is empty, so do not try to pull. Create the working branch:
    git checkout -b dev
  (If dev already exists, check it out instead and show me git status.)
Report Step 1 output before continuing.

STEP 2 — Install the zip.
- Confirm the zip exists: ls -lh ~/Downloads/iris-lilies-locked.zip
  If it is missing, STOP and tell me to download it first.
- Unzip it into the local directory root (not into a nested folder):
    unzip -o ~/Downloads/iris-lilies-locked.zip -d /Users/julius/project/christmas/iris-lilies
- Show me `ls -la`. The root must contain exactly these project files
  (plus .git): index.html, README.md, DOCUMENTATION.md, PROMPTS.md, .gitignore
- If the files landed inside a nested subfolder, STOP and report; do not
  move things around on your own.

STEP 3 — Verify the locked content. Do not edit index.html.
Run and show me the output:
  grep -c "para sa'yo, Iris" index.html
  grep -c "sana mapangiti ka nito" index.html
  grep -c "irisnavarroferrer" index.html
  grep -c "drag to move" index.html
  grep -i -c "lauren" index.html
  grep -i -c "garcia" index.html
  grep -i -c "santa" index.html
  grep -i -c "merry" index.html
Expected: the first four counts are 1 or more; the last four counts are 0
(grep exits non-zero on 0 matches — that is expected, not an error).
If any expected value does not match, STOP and report.

STEP 4 — Local preview check.
  python3 -m http.server 8000
Leave it running in the background / separate terminal, then verify:
  curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/
Expected: 200. Tell me to open http://localhost:8000 and check:
pink lilies, wording "para sa'yo, Iris / sana mapangiti ka nito . . . / — ju"
readable with dark stroke, drag/pinch/tap work, music starts on first tap.
Wait for my confirmation before Step 5. Do not commit before I confirm
the preview looks right.

STEP 5 — Commit and push (only after I confirm the preview).
  git add index.html README.md DOCUMENTATION.md PROMPTS.md .gitignore
  git status
  git commit -m "Iris pink lilies: locked v4 bouquet"
  git push -u origin dev
  git checkout main
  git merge dev
  git push -u origin main
Show me the output of each command. If push asks for authentication or
fails, STOP and show me the exact error; do not change remotes or use
force push under any circumstances.

STEP 6 — GitHub Pages + live check.
- Tell me to enable Pages in the browser if it is not already on:
  github.com/sojujuu/iris-lilies → Settings → Pages →
  Build and deployment: Deploy from a branch → Branch: main → / (root) → Save.
- After I say Pages is enabled, wait and check:
    curl -s https://sojujuu.github.io/iris-lilies/ | grep -c "sana mapangiti ka nito"
  Expected: 1 or more once Pages has deployed (it can take a few minutes;
  if it is 0 or 404 at first, report that and re-check, do not change code).
- Final report to me: branch state (git branch -vv), last commit
  (git log --oneline -3), remote (git remote -v), and the live URL result.

Rules for the whole task:
- Never edit index.html, README.md, DOCUMENTATION.md, or PROMPTS.md.
- Never force push. Never delete files. Never commit the zip itself.
- If anything is ambiguous or different from this prompt, stop and ask me
  with the exact output you saw.
