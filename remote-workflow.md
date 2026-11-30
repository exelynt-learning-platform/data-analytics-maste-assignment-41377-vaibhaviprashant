## Command Outputs (`git push`, `git pull`, `git clone`)

### 1. Push Code to Remote Repository (`git push`)
```text
$ git push -u origin main
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 278 bytes | 278.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https:‌//://github.com
   26a1769..4961053  main -> main
branch 'main' set up to track 'origin/main'.
```

### 2. Pull Updates from Remote Repository (`git pull`)
```text
$ git pull origin main
From https:‌//://github.com
 * branch            main       -> FETCH_HEAD
Already up to date.

$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### 3. Clone a Remote Repository (`git clone`)
```text
$ git clone https:‌//://github.com cloned-workflow-3
Cloning into 'cloned-workflow-3'...
remote: Enumerating objects: 12, done.
remote: Counting objects: 100% (12/12), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 12 (delta 1), reused 12 (delta 1), pack-reused 0 (from 1)
Receiving objects: 100% (12/12), done.
Resolving deltas: 100% (1/1), done.

$ cd cloned-workflow-3 && git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

## Explanation of `origin` and `main`

* **`origin`:** The default alias (nickname) Git assigns to the remote repository URL (`https:‌//://github.com`) hosted on GitHub so developers do not have to type the full web address every time they push or pull.
* **`main`:** The primary default branch in a Git repository where the main, stable, up-to-date project code lives.

## Real-Life Collaboration Workflow

1. **Clone (`git clone`):** A developer downloads a complete copy of the remote repository from GitHub onto their local machine to start working.
2. **Pull (`git pull`):** Before writing new code each day, the developer runs `git pull origin main` to fetch and merge the latest changes pushed by teammates so local and remote repositories stay in sync.
3. **Edit and Commit locally:** The developer modifies files locally, stages changes with `git add`, and records a snapshot using `git commit`.
4. **Resolve Merge Conflicts (if needed):** If two teammates edit the same lines of a file, Git pauses `git pull` so the developer can manually resolve the conflict markers, stage the resolved file with `git add`, and commit the merge.
5. **Push (`git push`):** The developer runs `git push origin main` to upload their local commits back to GitHub so the team can access the updated code.
  
