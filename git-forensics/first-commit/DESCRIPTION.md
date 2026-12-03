## Lesson: What is a commit, really?

Before we can find secrets hidden in git history, we need to understand what that history is made of.

A **repository** (or "repo") is just a normal folder with one extra hidden folder inside it called `.git/`.
Your files live in the normal folder; that part is called the **working tree**.
The `.git/` folder is git's database: it holds every saved version of every file, plus the record of who saved what and when.
If you delete `.git/`, the folder goes back to being an ordinary folder with no history at all.

You create a repository with `git init`:

```
hacker@dojo:~$ mkdir demo && cd demo
hacker@dojo:~/demo$ git init
Initialized empty Git repository in /home/hacker/demo/.git/
hacker@dojo:~/demo$ ls -a
.  ..  .git
```

### The three places a file can be

Saving a version in git is a two-step process, and this trips up a lot of people.
A file you're working on can be in three places:

1. **The working tree**: the file on disk that you edit with your editor.
2. **The staging area** (also called the "index"): a list of changes you've said you want in your *next* snapshot.
3. **The repository**: snapshots that have been permanently saved, called **commits**.

You move changes from the working tree to the staging area with `git add`, and from the staging area into a commit with `git commit`:

```
hacker@dojo:~/demo$ echo "hi" > notes.txt
hacker@dojo:~/demo$ git status
Untracked files:
        notes.txt
hacker@dojo:~/demo$ git add notes.txt
hacker@dojo:~/demo$ git status
Changes to be committed:
        new file:   notes.txt
hacker@dojo:~/demo$ git commit -m "Add notes"
```

Get into the habit of running `git status` constantly.
It always tells you which of the three places your changes are in, and it usually suggests the next command to run.

### What's inside a commit?

A commit is a snapshot of the whole project at one moment, plus some labels:

- the full contents of every tracked file at that moment,
- a **message** describing the change (the `-m "..."` part),
- an **author** name and email, and a **timestamp**,
- a pointer to the **parent** commit that came before it.

That parent pointer is what turns commits into a *history*: each commit points back to the one before, all the way to the first.
Every commit is also identified by a long hexadecimal **hash**, such as `3f9a1c27e0...`.
The hash is calculated from everything in the commit, so if anything changes (one byte of one file, the message, the author), the hash changes too.
You'll use these hashes constantly in the next challenges, and you can usually shorten them to the first 7 characters.

### Who are you? Git doesn't know (or care)

The first time you run `git commit` on a new machine, git may refuse:

```
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
```

This sounds like it wants your account details, but it doesn't.
**Git has no accounts.**
These two settings are just text that git copies into every commit you make, like writing a name on a sticky note.
Git never checks them against anything.
`--global` saves them in `~/.gitconfig`, so they apply to every repository on this machine; without `--global`, they apply only to the current repository.

You can see what's currently set with:

```
git config --global --list
```

And you can see the author of each commit with `git log`:

```
hacker@dojo:~/demo$ git log
commit 3f9a1c27e0b4d2...
Author: Your Name <you@example.com>
Date:   Wed Dec 2 14:03:11 2026 +0000

    Add notes
```

### Why this is a security problem

Because the author is just text, anyone can make a commit that *claims* to be from anyone.
There's nothing stopping you from setting your name to a famous developer, your professor, or your teammate.
Websites like GitHub will even show that person's profile picture next to the commit if the email matches their account, because they're matching text, not checking identity.

This has real consequences.
Security researchers have repeatedly shown how easy it is to make a malicious change look like it came from a trusted maintainer, hoping reviewers wave it through because of the name attached.
The fix is **commit signing**: a developer signs commits with a cryptographic key (GPG or SSH), and anyone can verify the signature with `git log --show-signature`.
Unsigned commits should be treated like an unsigned letter: the name at the bottom is a claim, not a proof.

### Fixing a commit you just made

Made a commit with the wrong message, a missing file, or the wrong author?
`git commit --amend` replaces your most recent commit with a new one:

```
# Fix the message of the last commit
git commit --amend -m "Better message"

# Add a forgotten file to the last commit
git add forgotten.txt
git commit --amend --no-edit

# Re-stamp the last commit with your *current* user.name / user.email
git commit --amend --reset-author --no-edit
```

Note that "amend" doesn't really edit the old commit.
Commits can never change (remember, the hash depends on the contents).
Instead git makes a brand-new commit and moves your branch to point at it.
The old one is still in the database for a while, and in **The Lost Branch** challenge you'll see how to find commits like that again.

## Your task

Prove that git will believe anything you tell it about who you are.

1. Create a repository at `/home/hacker/my-first-repo`.
2. Inside it, create a file named `hello.txt` (any contents) and commit it.
3. The latest commit must claim to be written by **`Linus Torvalds`** (the creator of git and Linux). Any email is fine, though `torvalds@linux-foundation.org` is the authentic touch.
4. Run `/challenge/check` to inspect your repository and get the flag.

If the checker complains, read its message, run `git status` and `git log`, and fix things with the commands from this lesson.

**Bonus thought:** after you're done, set your name back to something sensible with `git config --global user.name`, since your home folder (and `~/.gitconfig`) carries over to the other challenges.
