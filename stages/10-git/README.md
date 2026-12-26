# Stage 10 — Git / GitHub

**Status:** 🔄 Study started 27 Dec 2026 · labs 1–3 Jan 2027

**Format:** study first (~1 hour a night), then a 2–3 night lab sprint. Labs are done in your own practice repos, not in `devops-journey`. Each task is independent.

## Resources
- **Main video course:** Colt Steele, *The Git & Github Bootcamp* (Udemy): https://www.udemy.com/course/git-and-github-bootcamp/ — watch only the sections for each night's topic, at 1.25–1.5x.
- **Arabic alternative:** Tharwat Samy, *Master Git & GitHub: Essential Skills for Developers [Arabic]* (Udemy).
- **Pro Git** (free book, official Git site): https://git-scm.com/book/en/v2. The main reading.
- **Learn Git Branching** (interactive, visual): https://learngitbranching.js.org. Practice after each branching topic.

## How to study (works for every stage)
1. **Predict, then run.** Before each command, say what the graph will look like; then check with `git log --oneline --graph --all`.
2. **Break things on purpose** in a throwaway repo (`git reset --hard`, deleting branches). `git reflog` gets almost anything back.
3. **Visual first:** Learn Git Branching after each branching topic; the *Git Graph* extension in VS Code for real repos.
4. **Teach it back:** end each night by explaining the topic in 3 sentences in chat; Claude asks follow-up questions.
5. **Short quiz** at the end of each night to lock it in.

## Study plan
| Night | Topic | Read / practise |
|---|---|---|
| Sun 27 Dec | How Git thinks: working directory → staging area → commits; `init`, `add`, `commit`, `status`, `log`, `diff`, `.gitignore` | Pro Git 1.3, 2.1–2.3 |
| Mon 28 Dec | Undoing things: `restore`, `commit --amend`, `reset` (soft / mixed / hard), `revert`, `stash` | Pro Git 2.4, 7.3, 7.7 |
| Tue 29 Dec | Branches and merging: `branch`, `switch`, fast-forward vs 3-way merge, merge conflicts | Pro Git 3.1–3.3 · LGB: Introduction Sequence |
| Wed 30 Dec | Remotes and GitHub: `clone`, `fetch` vs `pull`, `push`, remote branches, SSH keys | Pro Git 2.5, 3.5 · LGB: Remote (Push & Pull) |
| Thu 31 Dec | Rebase, cherry-pick, tags; team workflow on GitHub: pull requests, reviews, branch protection | Pro Git 3.6, 2.6 · LGB: Ramping Up, Moving Work Around |
| Fri 1 – Sun 3 Jan | Labs: Basic → Intermediate → Advanced | `tasks.md` (ready before Thu 31 Dec) |

## Goal for the stage
By the end you can explain, without notes:
1. The difference between the working directory, staging area and a commit.
2. `reset` vs `revert`, and when each is safe.
3. `merge` vs `rebase`, and why you never rebase shared branches.
4. `fetch` vs `pull`.
5. How a pull request flow works in a team.
