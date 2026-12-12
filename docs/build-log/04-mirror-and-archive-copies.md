# 04 - Mirror copy and archive copy (manual)

## Goal

Copy one GitHub repository to GitLab in two ways, by hand, and see how
the two ways are different. The sync script will do the same work later,
so I want to understand every command first.

Test repository: `fastnetwork` (small, one branch, not important).

## Background: what I learned before the test

### Hashes come from the content

Every commit has an ID like `aedd03beee742ce401f145f3ea71b95b9dadee7b`.
Git does not pick this ID. It calculates the ID from the content of the
commit: the files, the message, the author, the time and the parent
commit. The same content always gives the same ID. If anything changes,
the ID changes.

This is also why SHA-1 and SHA-256 repositories cannot work together:
the same commit gets a different ID in each format.

### A branch is only a label

A branch is not a copy of the files. It is a name that points to one
commit. When I created the branch `mirror-test` from `main`, no files
were copied. Git only made a new label that points to the same commit:

```
aedd03beee742ce401f145f3ea71b95b9dadee7b commit	refs/heads/main
aedd03beee742ce401f145f3ea71b95b9dadee7b commit	refs/heads/mirror-test
```

Same hash, two names. This is why creating and deleting branches in Git
is very cheap.

### References (refs)

Branches and tags are references: names that point to commits.

| Location      | What is there |
|---------------|---------------|
| `refs/heads/` | Branches      |
| `refs/tags/`  | Tags          |
| `refs/pull/`  | Pull request refs that GitHub keeps (only if the repo has pull requests) |

## Steps

### 4.1 Prepare GitLab

I created two groups. A group is like a folder for projects.

- `github-archive` (Private)
- `github-work` (Private)

In each group I created a blank project named `fastnetwork`.
"Initialize repository with a README" was **off**, because the
repository must be empty. Otherwise GitLab creates its own first commit
and my push is rejected.

Result:

```
github-archive/fastnetwork
github-work/fastnetwork
```

### 4.2 Make a mirror clone

```bash
mkdir ~/mirror-test
cd ~/mirror-test
git clone --mirror https://github.com/Denisergocmen924/fastnetwork.git fastnetwork-mirror.git
cd fastnetwork-mirror.git
ls
```

```
HEAD  config  description  hooks  info  objects  packed-refs  refs
```

There are no project files. This is a **bare repository**:

- In a normal repository, Git's own data is in the hidden `.git` folder,
  and my working files are next to it.
- A bare repository has only Git's data, with no working files. It is
  for storing and copying, not for editing.
- Servers like GitHub and GitLab keep repositories as bare repositories.
  This is why bare repositories usually have names that end with `.git`.

What is inside:

| File / folder | What it is |
|---------------|------------|
| `objects/`    | Commits, files and folders, stored by their hash |
| `refs/`       | Branches and tags, one file each |
| `packed-refs` | Branches and tags stored together in one file |
| `HEAD`        | The default branch |
| `config`      | Settings of this repository |
| `hooks/`, `info/`, `description` | Helper files |

`git clone --mirror` copies **all** references of the source, not only
branches. A normal clone only creates the default branch locally.

To see all references:

```bash
git for-each-ref
```

```
aedd03beee742ce401f145f3ea71b95b9dadee7b commit	refs/heads/main
```

Each line has three parts: the hash of the commit, the type of the
object (`commit`), and the full name of the reference. There is no
`refs/pull/` line, so this repository never had a pull request.

### 4.3 Push to both GitLab projects

Working copy, same as GitHub:

```bash
git push --mirror homelab-gitlab:github-work/fastnetwork.git
```

Archive, add only:

```bash
git push homelab-gitlab:github-archive/fastnetwork.git --all
git push homelab-gitlab:github-archive/fastnetwork.git --tags
```

- `--mirror` makes the target the same as my local repository. It adds
  what is missing, overwrites what is different and deletes what is
  extra.
- `--all` pushes all branches. `--tags` pushes all tags. They add new
  things and move branches forward. They never delete anything on the
  target, and they refuse to overwrite history.

`homelab-gitlab` is the short name from my `~/.ssh/config`. It holds the
server address, port, user and SSH key.

### 4.4 Test 1: add a branch on GitHub

On GitHub I created the branch `mirror-test` from `main`.

Then I updated my local mirror:

```bash
git fetch --prune origin
git for-each-ref
```

- `git fetch origin` downloads new commits and references from GitHub.
  In a mirror clone, `origin` is GitHub. `fetch` only downloads. It does
  not change any working files (a bare repository has none).
- `--prune` deletes local references that do not exist on GitHub
  anymore.

```
aedd03beee742ce401f145f3ea71b95b9dadee7b commit	refs/heads/main
aedd03beee742ce401f145f3ea71b95b9dadee7b commit	refs/heads/mirror-test
```

I pushed to both projects again with the same commands as in 4.3.

**Result:** both `github-work` and `github-archive` had two branches,
`main` and `mirror-test`. When something is added, both copies act the
same.

### 4.5 Test 2: delete the branch on GitHub

On GitHub I deleted `mirror-test` (not `main`).

```bash
git fetch --prune origin
git for-each-ref
```

```
aedd03beee742ce401f145f3ea71b95b9dadee7b commit	refs/heads/main
```

`--prune` removed `mirror-test` from my local mirror, because it was
gone on GitHub.

I pushed to both projects again.

Before I checked GitLab, I made a guess: `github-work` will lose the
branch, because `--mirror` makes it the same as the source.
`github-archive` will keep the branch, because `--all` only adds.

**Result:** my guess was right.

| | `github-work` (`--mirror`) | `github-archive` (`--all`, `--tags`) |
|---|---|---|
| New branch on GitHub     | Added   | Added    |
| Deleted branch on GitHub | Deleted | **Kept** |

## Problems and questions

**Which copy uses `--mirror`?**
The first plan had the roles the other way around. I made it clear:
the archive is a backup and must never delete, and the working copy must
be the same as GitHub. So `--mirror` belongs to the working copy, and
the archive uses a normal push.
See [decision 0004](../decisions/0004-two-copies-archive-and-work.md).

**Why `.git` at the end of the address?**
The project name in GitLab is `fastnetwork`, without `.git`. Both
`.../fastnetwork` and `.../fastnetwork.git` work, because GitLab ignores
the `.git` at the end. Adding `.git` is a tradition for bare
repositories, and it is the same form that GitLab shows on the project
page. I use `.git` everywhere to be consistent.

**Not solved yet** (see decision 0004): a force push on GitHub, and work
done on `github-work` while GitHub is down.

## What I learned

- Commit IDs are calculated from the content. Same content, same ID.
- A branch is a label that points to a commit. Two branches can point to
  the same commit.
- A bare repository has only Git's data and no working files. Servers
  store repositories this way.
- `git clone --mirror` copies every reference of the source into a bare
  repository.
- `git for-each-ref` lists all references with their hashes.
- `git fetch` only downloads. `--prune` removes local references that
  were deleted on the source.
- `git push --mirror` makes the target the same as the source, including
  deletions.
- `git push --all` and `--tags` only add and move forward. They never
  delete.
- In GitLab, groups hold projects. A new project must be empty (no
  README) before the first push from an existing repository.
- I can predict the result of a command when I understand what it does.
  Testing by hand before automating is worth it.
