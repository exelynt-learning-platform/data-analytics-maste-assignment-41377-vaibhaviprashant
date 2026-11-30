# Data Analytics Project

## Project Overview
This repository demonstrates Git and GitHub collaboration workflows and best practices for a data analytics project.

## GitHub Issues & Pull Requests

* **GitHub Issues:** Used to track tasks, bug reports, feature requests, and data cleaning ideas. Each issue describes what needs to be done and can be assigned to team members with labels and milestones.
* **Pull Requests (PRs):** Used to propose merging code changes from a feature branch into the main assignment branch. A pull request lets teammates review code, run automated checks, discuss improvements, and approve changes before merging.

## Git Best Practices for Data Analytics Projects

1. **Use Feature Branches:** Keep the main branch clean and stable by developing new analyses, scripts, or documentation on dedicated feature branches (such as `feature/update-readme`) and merging via pull requests.
2. **Make Small, Focused Commits:** Group related changes into small, logical commits rather than committing an entire project at once.
3. **Write Clear Commit Messages:** Use descriptive, action-oriented commit messages (e.g., `Add .gitignore for data analytics project`) so teammates understand what changed and why.
4. **Never Commit Secrets or API Keys:** Store credentials and tokens in `.env` files and list `.env` in `.gitignore` so sensitive keys are never exposed on GitHub.
5. **Exclude Large Raw Datasets:** Keep heavy raw `.csv`, `.xlsx`, or database files out of Git using `.gitignore` to prevent repository bloat and slow clones.
6. **Clear or Export Notebook Outputs:** Exclude `.ipynb_checkpoints/` in `.gitignore` and clear heavy cell outputs (or export clean scripts/reports) before committing Jupyter notebooks to keep diffs readable.
