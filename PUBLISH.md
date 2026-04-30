# Publish this folder as a public GitHub repo (one link for customers)

This directory is a **standalone documentation bundle**. It is not coupled to any private Salesforce project.

**Example public copy (share this URL):** [github.com/charles-ensley/apex-coverage-cursor-playbook](https://github.com/charles-ensley/apex-coverage-cursor-playbook)

## Monorepo note (tech-ido-demo)

If this folder still lives inside **tech-ido-demo**, do **not** run `git init` here (you would nest a second repository inside the monorepo). Instead, copy this folder to a temp path and publish from there:

```bash
cp -R share/apex-coverage-cursor-playbook /tmp/apex-coverage-cursor-playbook
cd /tmp/apex-coverage-cursor-playbook
# then follow Option A or B below (git init, commit, push)
```

---

## Option A — GitHub CLI (`gh`)

1. Install [GitHub CLI](https://cli.github.com/) and run `gh auth login` if needed.
2. Open a terminal **in this folder** (the folder that contains `README.md`), after copying out of a monorepo if needed (see above).

3. Run:

```bash
git init
git add README.md LICENSE PUBLISH.md
git commit -m "Initial commit: Apex coverage Cursor playbook"
git branch -M main
gh repo create YOUR_ORG/apex-coverage-cursor-playbook --public --source=. --remote=origin --push
```

Replace `YOUR_ORG/apex-coverage-cursor-playbook` with your user or org and desired repo name.

4. Share the repo URL, for example `https://github.com/YOUR_ORG/apex-coverage-cursor-playbook`

## Option B — github.com UI

1. Create a **new public** repository (empty, no README).
2. From **this folder** (see Option A for the monorepo path):

```bash
git init
git add README.md LICENSE PUBLISH.md
git commit -m "Initial commit: Apex coverage Cursor playbook"
git branch -M main
git remote add origin https://github.com/YOUR_ORG/apex-coverage-cursor-playbook.git
git push -u origin main
```

## Keeping this bundle in sync

The canonical copy in the **tech-ido-demo** workspace also lives at `docs/apex-coverage-cursor-playbook.md`. When you change the playbook, update `README.md` here (or copy the file) before pushing the public repo.
