# Setting Up Git and Understanding the Git Environment

## 1. Git Installation & Version Verification (`git --version`)
Git was installed on Windows using the official Git for Windows installer (which includes Git Bash). Running `git --version` confirms that Git is properly installed and available in the system PATH.

```text
$ git --version
git version 2.53.0.windows.1
```

## 2. Global Git Configuration (`git config --global --list`)
Before making commits, Git requires a global username and email address so every commit is tagged with the author's identity. These settings were configured using `git config --global user.name` and `git config --global user.email`, and verified with `git config --global --list`:

```text
$ git config --global user.name "vaibhavi-54"
$ git config --global user.email "vahi.54.patil@gmail.com"
$ git config --global --list
user.name=vaibhavi-54
user.email=vahi.54.patil@gmail.com
core.autocrlf=true
```

## 3. Basic Git Bash / Terminal Commands (`pwd`, `ls`, `cd`)
To navigate and manage project folders in the Git Bash environment, three essential terminal commands were executed:
* **`pwd` (Print Working Directory):** Displays the full path of the current folder you are working in.
* **`ls` (List):** Lists all files and subdirectories inside the current folder.
* **`cd` (Change Directory):** Moves into another folder or back to the home directory.

```text
\$ pwd
/c/Users/HP

\$ ls
Desktop/  Documents/  Downloads/  cloned-workflow/  fresh-git-demo/  workflow-demo/

\(cd workflow-demo\) pwd
/c/Users/HP/workflow-demo
```
