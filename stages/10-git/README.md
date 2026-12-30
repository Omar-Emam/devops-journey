# Stage 10 — Git / GitHub

**Status:** 🔄 Studying

| Phase | Deadline |
|---|---|
| Study (whole topic) | **Sat 2 Jan 2027** |
| Labs ([tasks.md](tasks.md): Basic Sun 3, Intermediate Mon 4, Advanced Tue 5) | **Tue 5 Jan 2027** |

## Resources (picked from what the community recommends most)
1. **Main course — Colt Steele, *The Git & Github Bootcamp* (Udemy):** https://www.udemy.com/course/git-and-github-bootcamp/
   Four units: Git Essentials → Next Level Git → GitHub & Collaboration → The Tricky Bits. Watch at 1.25–1.5x. If short on time, skip the GitHub Pages section and the Git internals (hashing/objects) section.
2. **Reference — *Pro Git* (free book):** https://git-scm.com/book/en/v2. Use it to clear up anything the videos left fuzzy (chapters 2, 3 and 7.7 "Reset Demystified" are the most useful).
3. **Practice — Learn Git Branching:** https://learngitbranching.js.org. Do the levels after the branching, rebase and remote parts of the course.
4. **Practice game — Oh My Git!** (free, open source): https://ohmygit.org. Hands-on levels for branches, conflicts and recovery, using a real Git repo underneath.

## How to make it stick
1. **Watch the graph:** run `git log --oneline --graph --all` after every command, or use the *Git Graph* extension in VS Code.
2. **Predict, then run:** say what will happen before each command, then check.
3. **Break things on purpose** in a throwaway repo; get them back with `git reflog`.
4. **Teach it back:** send Claude a 3-sentence summary when you finish each unit; get follow-up questions and a short quiz.

## By the end you can explain, without notes
1. Working directory vs staging area vs commit.
2. `reset` vs `revert`, and when each is safe.
3. `merge` vs `rebase`, and why you never rebase shared branches.
4. `fetch` vs `pull`.
5. How a pull request flow works in a team.
