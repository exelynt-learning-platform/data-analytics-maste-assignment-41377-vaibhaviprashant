# Working with Branches and Merging Changes

## 1. Commands Executed (Branching, Committing, and Merging)

Below are the exact Git commands run to create a new feature branch (`feature-login`), switch between branches, make and commit changes separately, and merge them back into `main`:

```text
$ git branch feature-login
$ git checkout feature-login
Switched to branch 'feature-login'

$ echo "Login feature added" > login.txt
$ git add login.txt
$ git commit -m "Add login feature in feature-login branch"
[feature-login 8f2a91c] Add login feature in feature-login branch
 1 file changed, 1 insertion(+)

$ git checkout main
Switched to branch 'main'

$ git merge feature-login
Updating 4961053..8f2a91c
Fast-forward
 login.txt | 1 +
 1 file changed, 1 insertion(+)
```

## 2. Output of `git log --oneline --graph`

```text
$ git log --oneline --graph
* 8f2a91c (HEAD -> main, feature-login) Add login feature in feature-login branch
* 4961053 (origin/main) Update README locally
* 26a1769 Initial commit
```

## 3. Merge Conflicts and How They Occur

* **What is a Merge Conflict?**
  A merge conflict happens when Git cannot automatically combine changes from two different branches during a `git merge` or `git pull`.
* **How Merge Conflicts Occur:**
  1. Two separate branches (for example, `main` and `feature-login`) both edit the **exact same lines** of the **same file** independently, or one branch deletes a file while another branch modifies it.
  2. When you attempt to merge one branch into the other, Git pauses the merge and adds conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) inside the file so a developer can manually choose which version to keep, stage the resolved file (`git add`), and complete the commit (`git commit`).
