## Lesson: Reading history

In the last challenge you learned that a commit is a full snapshot of a project, and that each commit points to its parent.
Put those together and a repository becomes a time machine: you can look at, and even go back to, any moment the project was ever committed.

For this challenge, a repository for a small bakery website has been created for you at `/challenge/repo`.
One of the developers saved something private in it and then "cleaned it up."
Let's learn the tools to see what they cleaned up.

```
cd /challenge/repo
```

### `git log`: the list of snapshots

`git log` lists commits, newest first:

```
hacker@dojo:/challenge/repo$ git log
commit da886de1c2...  (HEAD -> main)
Author: Sam Rivera <sam@devilbakery.example>
Date:   Wed Sep 9 14:18:00 2026 +0000

    More sugar in banana bread

commit 68c94b1...
...
```

That's a lot of text per commit.
Some options you'll use all the time:

| Command | What it shows |
|---|---|
| `git log --oneline` | One line per commit: short hash + message |
| `git log --stat` | Which files each commit changed, and how much |
| `git log -p` | The full **patch** (exact lines added/removed) of each commit |
| `git log -- <file>` | Only commits that touched that file |
| `git log --author=Sam` | Only commits whose author matches |
| `git log -n 3` | Only the 3 most recent commits |

You can combine them, for example `git log --oneline --stat -- recipes/`.
If the output is long, git opens it in a **pager**: use the arrow keys to scroll, `/` to search, and `q` to quit.

### `HEAD` and branches

In the log you'll see `(HEAD -> main)` next to the newest commit.
Two important names:

- **`main`** is a **branch**: a movable label that points at a commit. Each time you commit on `main`, the label moves forward to the new commit.
- **`HEAD`** means "where I am right now." Usually it points at a branch, which points at a commit.

You can count backwards from `HEAD`: `HEAD~1` is the parent of the current commit, `HEAD~2` the grandparent, and so on.
Anywhere git expects a commit, you can use a full hash, a short hash, a branch name, or one of these `HEAD~N` expressions.

### `git show`: look at one commit

`git show <commit>` prints a commit's details and its patch, meaning exactly what changed:

```
hacker@dojo:/challenge/repo$ git show HEAD
commit da886de...
Author: Sam Rivera <sam@devilbakery.example>

    More sugar in banana bread

diff --git a/recipes/banana-bread.md b/recipes/banana-bread.md
--- a/recipes/banana-bread.md
+++ b/recipes/banana-bread.md
@@ -3,4 +3,4 @@ Banana Bread
 - 3 ripe bananas
 - 2 cups flour
-- 1/2 cup sugar
+- 3/4 cup sugar
```

Lines starting with `-` were removed and lines starting with `+` were added.
This is called a **diff**.

There's a second, extremely useful form: `git show <commit>:<path>` prints a whole file *as it was in that commit*, without changing anything on disk:

```
git show HEAD~3:README.md
```

### `git diff`: compare any two moments

`git diff <commitA> <commitB>` shows everything that changed between two commits.
With no arguments, `git diff` shows changes in your working tree that you haven't staged yet.

### `git checkout`: actually travel back

Sometimes you want the whole project on disk exactly as it was in the past, to run old code for example.
`git checkout <commit>` rewrites your working tree to match that commit:

```
hacker@dojo:/challenge/repo$ git checkout 654eab5
Note: switching to '654eab5'.

You are in 'detached HEAD' state. ...
```

"Detached HEAD" sounds scary but just means HEAD points directly at a commit instead of at a branch.
Look around with `ls` and `cat` as much as you like.
When you're done, return to the present with:

```
git checkout main
```

(Newer versions of git also have `git switch --detach <commit>` and `git switch main`, which do the same thing with clearer names.)

### Why "I deleted it" doesn't mean deleted

Here's the key idea of this whole module.
When the developer in this repository noticed their mistake, they edited the file and made a new commit.
The new commit's snapshot doesn't contain the secret, but **the old commit still does**, and old commits never change.
Anyone with a copy of the repository has every snapshot, including the bad one.

Deleting a secret in a new commit only hides it from people who look at the latest version.
For an attacker, `git log -p` is one of the first commands they run on a leaked repository.
The only real fix is to **assume the secret is compromised and change it** (rotate the password, revoke the API key), and *then* optionally rewrite history to remove it.

## Your task

The repository at `/challenge/repo` contains a file named `notes.txt`.
Right now it says there's nothing to see.
It didn't always say that.

Find the version of `notes.txt` that contained the admin password: that's your flag.

Try to solve it at least two different ways (for example, with `git show` and with `git checkout`) so both techniques stick.

<details>
<summary>Stuck? Click for a hint.</summary>

Start with `git log --oneline -- notes.txt` to list only the commits that touched `notes.txt`.
Then look at the oldest one.

</details>
