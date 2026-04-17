# scaffold-claude-skills-repo

Scaffolds a public GitHub repository for a personal collection of Claude skills.

## Usage

```
/scaffold-claude-skills-repo
```

Claude will ask for a repo name and target directory, then create the folder structure, write the README and .gitignore, initialise a git repo, and make an initial commit. It will not push — you handle the remote setup.

## What gets created

```
<repo-name>/
├── README.md        # project overview, install guide, skills index, contributing guide
├── .gitignore       # OS and editor noise
└── skills/
    └── .gitkeep     # placeholder so the folder is tracked by git
```

## After running the skill

```bash
cd <repo-name>
git remote add origin https://github.com/<you>/<repo-name>.git
git push -u origin main
```
