## Lesson: When the `.git` folder goes public

Everything you've learned in this module comes together here, in one of the most common web security mistakes there is.

### How it happens

Many small websites are deployed in the simplest possible way: the developer runs `git clone` (or `git pull`) directly inside the web server's public folder.
The website works perfectly.
But remember: a repository is a normal folder **plus a hidden `.git/` folder**.
The web server doesn't know `.git` is special.
If nobody told it to block that folder, it happily serves it to anyone who asks:

```
https://example.com/index.html     <- the website
https://example.com/.git/HEAD      <- ...and its entire git database
```

Anyone who downloads that folder gets the full history of the site, including every config file, password, and API key ever committed, even ones the developer later deleted.
Automated scanners constantly probe websites for `/.git/HEAD`, and security researchers who have scanned large numbers of sites keep finding exposed repositories.

### What's inside `.git`?

You've already seen parts of it in **The Lost Branch**.
Here's the full map of the important pieces:

| Path | What it is |
|---|---|
| `.git/HEAD` | Which branch is checked out (`ref: refs/heads/main`) |
| `.git/refs/heads/` | One file per branch, each containing a commit hash |
| `.git/objects/` | The database: every commit, file version, and folder listing, compressed |
| `.git/index` | The staging area |
| `.git/config` | Repository settings, sometimes including remote URLs with usernames or tokens embedded in them |
| `.git/logs/` | The reflog |

Git stores three main kinds of **objects** in `.git/objects/`:

- **blobs**: the contents of one file at one moment,
- **trees**: a folder listing (names pointing to blobs and other trees),
- **commits**: a pointer to a tree, plus author, message, and parent commit(s).

Each object is saved as a file named after its hash: the object `c01c1b1d2...` lives at `.git/objects/c0/1c1b1d2...` (the first two characters are the folder name).
You can inspect any object with `git cat-file`:

```
git cat-file -t <hash>    # what type is it? (blob, tree, commit)
git cat-file -p <hash>    # print it in readable form
```

Try it on any repository: `git cat-file -p HEAD` shows the raw commit, then `-p` the tree hash it lists, then `-p` one of the blob hashes inside.
That's exactly how git itself walks from a branch name down to file contents.

### Downloading an exposed repository

If the web server shows **directory listings** (a page listing the files in a folder when you visit the folder's URL), you can simply mirror the whole `.git` folder recursively:

```
wget -r -np -nH http://site/.git/
```

- `-r` recursive: follow links from each listing page,
- `-np` no parent: don't wander up out of `.git/`,
- `-nH` no host directory: save into `./.git/` instead of `./site/.git/`.

Once you have a `.git` folder on your machine, every command from this module works on it.
The working tree will be empty (you only downloaded the database), so `git status` will say every file is deleted.
That's fine: `git log`, `git show`, and friends read straight from the database, and `git checkout -- .` or `git restore .` will recreate the files.

**What if directory listing is turned off?**
Then you can't see the file names, but git's layout is predictable.
`.git/HEAD` names the branch; the branch file gives a commit hash; that commit's object tells you its tree's hash and parent's hash; each tree tells you more hashes; and so on.
Because every object's path is determined by its hash, you can fetch the whole repository one known file at a time.
Tools such as **git-dumper** automate exactly this walk.
(Packed objects in `.git/objects/pack/` make this a little harder, but `.git/objects/info/packs` sometimes names the pack files.)

### How to prevent it

- Don't deploy with `git clone` into a public folder. Use a build step that copies only the files the site needs.
- If you must, block hidden folders in the web server's configuration (for example, deny any URL path containing `/.git`).
- Turn off directory listings.
- And, as always: secrets don't belong in the repository. Once one has been committed, rotate it.

## Your task

ForkFinder is a campus food review site.
Its developer deployed it straight from their git repository.

Start the web server by running:

```
/challenge/server
```

Leave it running, open a **second terminal**, and visit `http://127.0.0.1:8080/` (try `curl http://127.0.0.1:8080/`).
You can't read the site's files directly from the filesystem; you'll have to go through the web server, like a real attacker on the internet would.

The site used to have an admin dashboard.
Its developer removed it from the public site, but the database password is still somewhere in the site's history.
Get it: it's your flag.

<details>
<summary>Stuck? Click for a hint.</summary>

Work in a fresh folder (`mkdir ~/loot && cd ~/loot`), mirror `http://127.0.0.1:8080/.git/` with `wget`, and then use what you learned in **Needle in the History**: which file was deleted?

</details>

**Congratulations!** If you've finished all five challenges, you can now read, search, and recover a git repository's history, and you know why "I deleted it" is never the end of a leaked secret.
