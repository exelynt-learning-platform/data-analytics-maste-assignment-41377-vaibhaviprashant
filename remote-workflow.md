Command Outputs (`git push`, `git pull`, `git clone`)

1. Push Code to GitHub (`git push`)
```text
$ git add index.html
$ git commit -m "Add homepage structure"
[main 3a4b5c6] Add homepage structure
 1 file changed, 5 insertions(+)
$ git push -u origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Writing objects: 100% (3/3), 312 bytes | 312.00 KiB/s, done.
To https://github.com
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

2. Pull Updates from Remote (`git pull`)
```text
$ git pull origin main
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 295 bytes | 295.00 KiB/s, done.
From https://github.com
 * branch            main       -> FETCH_HEAD
Updating 3a4b5c6..7d8e9f0
Fast-forward
 index.html | 2 ++
 1 file changed, 2 insertions(+)
```

3. Clone a Repository (`git clone`)
```text
$ git clone https://github.com
Cloning into 'git-remote-demo'...
remote: Enumerating objects: 7, done.
remote: Counting objects: 100% (7/7), done.
remote: Total 7 (delta 0), reused 3 (delta 0), pack-reused 0
Receiving objects: 100% (7/7), done.
```

Explanation of `origin` and `main` :

`origin`:The default alias (nickname) that Git gives to the remote repository URL (`https://github.com`) hosted on GitHub. Instead of typing the full web address every time, developers simply use `origin` when running `git push` or `git pull`.
`main`: The primary default branch in a Git repository where the stable, production-ready version of the project code lives.

Real-Life Collaboration Workflow:

1. Clone (`git clone`): When a new developer joins a team project, they run `git clone` once to download a complete copy of the remote repository from GitHub onto their local computer.
2. Pull before starting (`git pull`): Before writing new code each day, developers run `git pull origin main` to fetch and merge the latest changes pushed by teammates so their local repository stays in sync.
3. **Edit, Stage, and Commit locally:** The developer makes changes locally, stages them with `git add`, and saves a snapshot using `git commit -m "meaningful message"`.
4. **Push to share (`git push`):** Once the feature or fix is tested, the developer runs `git push origin main` to upload their local commits to GitHub so the rest of the team can access the updated code.
5.
