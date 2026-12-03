You've probably used git a hundred times: `git add`, `git commit`, `git push`, done.
But most people never think about what git actually *stores*.
Git is a time machine.
Every version of every file you have ever committed is kept, forever, inside a hidden `.git/` folder, even after you "delete" the file.

That makes git one of the most common places for secrets to leak.
A developer accidentally commits a password or API key, notices a minute later, deletes the file, commits again, and moves on.
The latest version of the project looks clean.
But the secret is still sitting in the history, waiting for anyone who knows where to look.
Security researchers and attackers both scan public repositories for exactly this kind of mistake, all day, every day.

In this module you'll learn to be the person who knows where to look:

1. **Who Wrote This?** Make your first commit, and learn why the "author" of a commit proves nothing.
2. **Time Travel:** Read a repository's history and view files as they were in the past.
3. **Needle in the History:** Search hundreds of commits for a secret someone tried to delete.
4. **The Lost Branch:** Recover work from a branch that was deleted.
5. **The Exposed .git Folder:** Download a website's accidentally published `.git` folder and rebuild its history.

### How these challenges work

You do **not** need a GitHub account or any internet access.
Git is a program that runs entirely on your own machine; GitHub is just one website people upload repositories to.
Everything in this module happens locally inside your pwn.college workspace.

Each challenge has its own lesson right in its description, so read it before you start.
Unless a challenge says otherwise, its repository is created for you at `/challenge/repo` when the challenge starts.
If you break something, just restart the challenge to get a fresh copy.

Useful references while you work:

- `git help <command>` (for example `git help log`) opens the full manual for any command.
- [Pro Git](https://git-scm.com/book/en/v2), the free official git book. Chapters 2, 3 and 10 are especially relevant.

This module was created by [Sridhana Murugan](https://github.com/SriM179).
