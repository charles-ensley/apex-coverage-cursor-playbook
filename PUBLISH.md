# Publish this folder as a public GitHub repo (one link for customers)

This directory is a **standalone documentation bundle**. It is not coupled to any private Salesforce project.

## Option A — GitHub CLI (`gh`)

1. Install [GitHub CLI](https://cli.github.com/) and run `gh auth login` if needed.
2. Open a terminal **in this folder** (the folder that contains `README.md`).

   If you are inside the **tech-ido-demo** monorepo, that is:

   `tech-ido-demo/share/apex-coverage-cursor-playbook/`

3. Run:

```bash
git init
git add README.md LICENSE PUBLISH.md
git commit -m "Initial commit: Apex coverage Cursor playbook"
gh repo create YOUR_ORG/apex-coverage-cursor-playbook --public --source=. --remote=origin --push
```

Replace `YOUR_ORG/apex-coverage-cursor-playbook` with your user or org and desired repo name.

3. Share the repo URL, e.g. `https://github.com/YOUR_ORG/apex-coverage-cursor-playbook`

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
