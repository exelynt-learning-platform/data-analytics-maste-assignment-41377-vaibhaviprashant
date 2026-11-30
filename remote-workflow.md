## Command Outputs (git push, git pull, git clone)

### 1. Push Code to Remote Repository (git push)
```text
$ git push -u origin main
Enumerating objects: 5, done.
Counting objects:  20% (1/5)
Counting objects:  40% (2/5)
Counting objects:  60% (3/5)
Counting objects:  80% (4/5)
Counting objects: 100% (5/5)
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects:  50% (1/2)
Compressing objects: 100% (2/2)
Compressing objects: 100% (2/2), done.
Writing objects:  33% (1/3)
Writing objects:  66% (2/3)
Writing objects: 100% (3/3)
Writing objects: 100% (3/3), 295 bytes | 295.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas:   0% (0/1)        
remote: Resolving deltas: 100% (1/1)        
remote: Resolving deltas: 100% (1/1), completed with 1 local object.        
To https://github.com/vaibhavi-54/git-remote-demo.git
   080dba7..3fc4fd5  main -> main
branch 'main' set up to track 'origin/main'.
```

## Explanation of origin and main

* **origin:** The default alias (nickname) Git assigns to the remote repository URL () hosted on GitHub so developers do not have to type the full web address every time they push or pull.
* **main:** The primary default branch in a Git repository where the main, stable, up-to-date project code lives.

## Real-Life Collaboration Workflow

1. **Clone (git clone):** A developer downloads a complete copy of the remote repository from GitHub onto their local machine to start working.
2. **Pull (git pull):** Before writing new code each day, the developer runs git pull origin main to fetch and merge the latest changes pushed by teammates so local and remote repositories stay in sync.
3. **Edit and Commit locally:** The developer modifies files locally, stages changes with git add, and records a snapshot using git commit.
4. **Push (git push):** The developer runs git push origin main to upload their local commits back to GitHub so the team can access the updated code.
