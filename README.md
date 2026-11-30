# Data Analytics Version Control Project

## Project Overview
This project demonstrates an end-to-end Git and GitHub version control workflow for a data analytics repository, including structured project folders (`data/` and `notes/`), meaningful commits, feature branching, pull request merging, and security best practices via `.gitignore`.

## Folder Structure
```text
├── .gitignore
├── README.md
├── data/
│   └── sales.csv
└── notes/
    └── analysis-notes.md
```

## Setup & Remote Connection Steps
1. Initialize local Git repository: `git init`
2. Stage and commit project files: `git add .` and `git commit -m "Initial commit"`
3. Connect to public GitHub repository: `git remote add origin https://github.com/vaibhavi-54/git-remote-demo.git`
4. Push all branches to remote: `git push -u origin --all`

## Merge Conflict Resolution Explanation
When two branches edit the same lines of the same file, Git pauses `git merge` and inserts conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). To resolve a conflict:
1. Open the conflicted file and choose or combine the desired changes while removing the conflict markers.
2. Stage the resolved file using `git add <filename>`.
3. Complete the merge with `git commit -m "Resolve merge conflict"`.

## Commit History (`git log --oneline --graph`)
```text
\$ git log --oneline --graph
*   e9a41b2 (HEAD -> main, origin/main) Merge pull request #2 from feature/add-q1-summary
|\  
| * 7c3d810 (feature/add-q1-summary) Add March and Q1 summary to analysis notes
|/  
* 5b1f09a Add initial data analysis notes in notes folder
* 3d8e42c Add initial sales dataset in data folder
* 1a9c74b Add .gitignore to exclude sensitive and temporary files
* 23505d0 Initial commit
```
