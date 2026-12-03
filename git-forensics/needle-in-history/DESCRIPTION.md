## Lesson: Searching history at scale

In **Time Travel**, the repository had nine commits and the secret was in a file with an obvious name.
Real projects are not that kind.
A repository that's been alive for a few years can easily have thousands of commits from dozens of people, and the commit that leaked a secret will usually have a completely boring message.
Nobody writes "accidentally committed the production password."

So instead of reading history, you need to **search** it.
This challenge's repository at `/challenge/repo` has about a hundred commits from five developers.
Scrolling through `git log -p` would take forever, and nobody in the commit messages admits to anything.

```
cd /challenge/repo
git log --oneline | wc -l
```

Let's look at the techniques professionals (and attackers) use.

### Technique 1: Search for the *change*, not the message — `git log -S`

`git log -S <text>` (called the **pickaxe**) lists only commits that changed the number of times `<text>` appears in the project.
In other words: commits that **added or removed** that text.

```
git log --oneline -S 'API_KEY'
```

If a secret was added in one commit and removed in a later one, the pickaxe finds *both*.
Add `-p` to see the actual patches:

```
git log -p -S 'API_KEY'
```

There's also `git log -G <regex>`, which matches any commit whose diff contains a line matching a regular expression.
It's slower but more flexible, for example `git log -G 'PASS(WORD)?\s*='`.

What should you search for?
Think like the developer who made the mistake.
Secrets tend to sit next to words like `password`, `passwd`, `secret`, `token`, `key`, `credential`, `PRIVATE KEY`, and `DB_`.
Cloud providers also use recognizable prefixes for their keys (Stripe live keys start with `sk_live_`, AWS access keys with `AKIA`, GitHub tokens with `ghp_`).
And of course on pwn.college, every flag starts with `pwn.college{`.

### Technique 2: Look for deleted files — `--diff-filter`

`git log --diff-filter=D` shows only commits that **deleted** files.
Deleted files are interesting, because people delete things they regret committing:

```
git log --oneline --diff-filter=D --name-only
```

`--name-only` lists the affected file names under each commit.
Swap `D` for `A` to see **added** files, or `M` for **modified**.

Once you've found a commit that deleted a file, the file still exists in that commit's *parent*.
The `^` suffix means "the parent of" (so `abc1234^` is the commit just before `abc1234`), which lets you use `git show` from the last challenge:

```
git show <deleting-commit>^:path/to/the/file
```

### Technique 3: Search every snapshot — `git grep`

`git grep <pattern>` is like the normal `grep -r`, but it searches files inside git.
On its own it searches the current version.
Give it a commit and it searches that snapshot instead, without checking anything out:

```
git grep -n 'password' HEAD~50
```

You can even search *every* commit at once.
`git rev-list --all` prints the hash of every commit in the repository, so:

```
git grep 'password' $(git rev-list --all)
```

This can print a lot of duplicate matches (a file that never changed matches in every commit), so pipe it through `sort -u` or `head`.

### Why can't I just `grep -r` the `.git` folder?

Try it: `grep -r password .git` finds almost nothing useful.
That's because git **compresses** everything it stores (with zlib), and older repositories pack thousands of objects together into big `.pack` files.
The data is all there, but you need git, or a tool that understands git's format, to read it.

### Automated secret scanners

What you're doing by hand is exactly what automated tools do across millions of public repositories.
Tools like **gitleaks** and **TruffleHog** walk every commit and test the contents against hundreds of patterns for known key formats.
GitHub runs its own secret scanning on public repositories, and many cloud providers automatically revoke keys they find leaked there.
Attackers run the same kind of scanners, which is why a leaked key on a public repository can be abused within minutes.

Two lessons for when you're the developer:

1. **Keep secrets out of the repository in the first place.** Put them in environment variables or a file listed in `.gitignore` *before* you create it, and commit only an example file with fake values (this repository has one: `config/example.env`).
2. **If a secret is ever committed, rotate it.** Deleting the file, as the developer here did, protects nothing.

## Your task

Somewhere in the history of `/challenge/repo`, a developer committed the real production database password and quietly deleted it a few commits later.
The commit messages won't help you.

Find the password: it's your flag.

Try more than one of the techniques above: they each find the secret from a different angle, and in the real world you won't always know what you're looking for.

<details>
<summary>Stuck? Click for a hint.</summary>

Compare `config/example.env` in the current version with what's listed by `git log --diff-filter=D --name-only --oneline`.
Real config files are often named after their example files.

</details>
