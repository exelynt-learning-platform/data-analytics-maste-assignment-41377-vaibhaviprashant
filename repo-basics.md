# Git Repository Basics

## 1. Repository Initialization & `git status` Output

```text
$ mkdir my-git-project
$ cd my-git-project
$ git init
Initialized empty Git repository in C:/Users/HP/my-git-project/.git/

$ echo "Hello Git! This is my initial project file." > index.txt
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.txt

nothing added to commit but untracked files present (use "git add" and/or "git commit")
```

## 2. What is the `.git` Folder?

The **`.git` folder** is a hidden directory automatically created inside the root of a project when you run `git init`. It is the core heart of a Git repository and stores:
* **Complete Commit History:** Every saved snapshot (`commit`) of the project over time.
* **Branches and HEAD Pointers:** Information about all branches (like `main`) and which branch is currently checked out.
* **Staging Area (`index`) & Configuration:** Metadata tracking staged changes, remote repository URLs, and local Git settings.
* **Why it matters:** Without the `.git` folder, a directory is just a normal folder on your computer—deleting `.git` removes all version control history while keeping your working files intact.

## 3. The Three Git File States

Git tracks files across three main states as you work on a project:

1. **Modified (Working Directory):**
   * You have created a new file (`Untracked`) or edited an existing tracked file in your project folder, but you have not yet marked those changes to go into the next commit.
2. **Staged (Staging Area / Index):**
   * You have run `git add <filename>` to place your modified or new files into the staging area, signaling to Git that these exact changes are ready to be included in the next commit snapshot.
3. **Committed (Local Repository / `.git` directory):**
   * You have run `git commit -m "message"`, permanently saving the staged snapshot into the `.git` database along with a unique commit hash, author, timestamp, and commit message.
