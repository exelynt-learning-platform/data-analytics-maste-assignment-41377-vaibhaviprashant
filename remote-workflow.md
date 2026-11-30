To https://github.com/vaibhavi-54/git-remote-demo.git
   26a1769..4961053  main -> main
From https://github.com/vaibhavi-54/git-remote-demo
 * branch            main       -> FETCH_HEAD
Already up to date.
Cloning into 'cloned-workflow-2'...

------------------------------------------------------------------------------------------
Explanation of origin and main

origin: The default alias (nickname) Git gives to the remote repository URL on GitHub so developers do not have to type the full web address every time they push or pull.
main: The primary default branch in a Git repository where the stable, up-to-date project code lives.

Real-Life Collaboration Workflow

1. Clone (git clone): A developer downloads a complete copy of the remote repository from GitHub onto their local computer to start working.
2. Pull (git pull): Before writing new code each day, the developer runs git pull origin main to fetch and merge the latest changes pushed by teammates so local and remote repositories stay in sync.
3. Edit and Commit locally:The developer makes edits locally, stages them with git add, and records a snapshot using git commit.
4. Push (git push): The developer runs git push origin main to upload their local commits back to GitHub so the rest of the team has the updated code.
 
