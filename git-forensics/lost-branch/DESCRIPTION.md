## Lesson: Branches, references, and the reflog

So far, every secret was still reachable by walking backwards through `main`'s history.
But what if the commit isn't on `main` at all, and the branch it was on has been deleted?
`git log --all` won't show it.
Is it gone?

Usually not.
To see why, we need to understand what a branch really is.

### A branch is just a file with a hash in it

You've seen that each commit points to its parent.
A **branch** is simply a name that points to one commit, the newest one on that line of work.
Git literally stores it as a tiny text file:

```
hacker@dojo:/challenge/repo$ cat .git/refs/heads/main
1b4aa1b9f3e...
hacker@dojo:/challenge/repo$ cat .git/HEAD
ref: refs/heads/main
```

That's it.
`main` is a file containing a hash, and `HEAD` is a file saying "I'm on main."
Names like these are called **references** or **refs** (tags are refs too, under `.git/refs/tags/`).

Creating a branch creates a new ref file, and committing moves the current branch's ref forward to the new commit:

```
git branch                 # list branches; * marks the current one
git switch -c experiment   # create a branch named "experiment" and switch to it
git switch main            # switch back to main
git log --oneline --all --graph   # draw every branch's history as a tree
```

(`git checkout -b experiment` and `git checkout main` are the older spellings of the same commands.)

### Deleting a branch deletes the label, not the commits

`git branch -D experiment` deletes the ref file `.git/refs/heads/experiment`.
That's all.
The commits that were on the branch stay in the object database; they just have no label pointing at them anymore.
Commits like that are called **unreachable** or **dangling**: `git log`, even with `--all`, can't find them, because it only starts walking from refs.

Git *does* eventually clean up unreachable objects, through a garbage collector (`git gc`), but only after they've been unreachable for a while (by default, about two weeks to a month).
Until then, they can be recovered if you know their hash.
So how do you find a hash nobody points to?

### The reflog: git's diary

Every time `HEAD` moves (when you commit, switch branches, check out an old commit, amend, reset, or merge), git writes a line in a private diary called the **reflog**:

```
hacker@dojo:~/demo$ git reflog
1b4aa1b HEAD@{0}: commit: Add README
24f46a6 HEAD@{1}: checkout: moving from experiment to main
e0a4fd7 HEAD@{2}: commit: Try something
24f46a6 HEAD@{3}: checkout: moving from main to experiment
...
```

Read it from the bottom up and it tells the story of everything that happened in this copy of the repository, including commits on branches that no longer exist.
`HEAD@{2}` means "where HEAD was two moves ago," and you can use it anywhere you'd use a commit hash:

```
git show HEAD@{2}
git show HEAD@{2}:some/file.txt
```

The reflog is your safety net as a developer.
Ran `git reset --hard` and lost work?
Deleted the wrong branch?
Amended a commit and want the old one back?
`git reflog` almost always has the hash you need.
To bring a lost commit back for good, just point a new branch at it:

```
git branch rescued e0a4fd7
```

### When there's no reflog: `git fsck`

The reflog is local.
It isn't copied by `git clone` or `git push`, and it can be deleted.
For a deeper search, `git fsck` (file system check) examines every object in the database and can report the ones nothing points to:

```
git fsck --lost-found
git fsck --no-reflogs     # also report commits that only the reflog remembers
```

Look for lines like `dangling commit <hash>`, then `git show <hash>`.

### Why this matters for security

Developers often believe that deleting a branch, or "undoing" a commit with `git reset`, erases what was on it.
It doesn't, not right away.
If a laptop, a backup, a server's deployment folder, or a CI machine has a copy of that `.git` folder, the "deleted" work is still in it.
Forensic investigators rely on exactly this to reconstruct what happened in a repository, and attackers who steal a `.git` folder can do the same.

## Your task

The developer of the dice game at `/challenge/repo` worked on a secret feature on its own branch, then changed their mind, switched back to `main`, and force-deleted the branch.

```
cd /challenge/repo
git branch
git log --all --oneline
```

The branch is gone and `--all` shows nothing suspicious.
Recover the work from the deleted branch: the flag is inside.

Once you've found it, try the other method too (if you used the reflog, find the same commit with `git fsck`), and then rescue it properly with `git branch rescued <hash>` and look at `git log --all --oneline --graph`.

<details>
<summary>Stuck? Click for a hint.</summary>

Run `git reflog` and look for a line about moving to a branch that `git branch` doesn't list anymore.

</details>
