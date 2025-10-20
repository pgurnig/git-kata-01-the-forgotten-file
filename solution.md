# Solution: Git Challenge 01 — Forgotten File Fix

## Starting Fresh

Before beginning this challenge, ensure you’re starting from a clean working directory.  
If you’ve already run through this exercise once, remove any previous Git history and the extra file so you can start cleanly:

```bash
rm -rf .git
rm quotes_thursday.txt
```

Then reinitialize your repository and proceed with the steps below.


This challenge simulates a common real-world scenario: you made your first commit but later realized you forgot to include a file. The goal is to fix the omission so that your history appears clean, as if the file had been there all along.

---

You began by initializing your local repo, then staging and committing all the current project files:

```bash
git init
git add .
git status
git commit -m "Initial commit"
```

`git add .` stages **all** files in the current directory, including any new, modified, or deleted files. It’s convenient for quick setup but **not always a best practice** — especially in larger projects — since it can accidentally include files you didn’t intend to commit. A more precise approach is to use `git add <filename>` to explicitly stage only the files you want. 

Running `git status` helps confirm what’s staged before committing. 

Finally, `git commit -m "Initial commit"` records the first snapshot of your project’s history.

If you enter `git status` now, you should see:
```bash
On branch main
nothing to commit, working tree clean
```

If you're new to `git`, the language *working tree* might be unfamiliar. *Working tree* refers to the files in your local project. *Clean* simply means that the local files match what's been committed.

Let's create the missing file that should have been part of the original commit:

```bash
vim quotes_thursday.txt
```

Here's some text for that file.
>"We are what we repeatedly do. Excellence, then, is not an act, but a habit." – Aristotle

At this point, your repository history still only includes the original commit. To confirm that, view the log:

```bash
git log
```

`git log` shows the commit history, including the commit message, author, date, and unique commit hash. Note the hash so you could compare it later and see that it changed after your amendment.

Let's review the state of our repo by:

```bash
git status
```

`git status` now shows the new file is not part of the repo.

```bash
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        quotes_thursday.txt

nothing added to commit but untracked files present (use "git add" to track)
```

To fix the omission and make it appear as though the missing file had always been there, amend the most recent commit:

```bash
git commit --amend
```

This command reopens the last commit and allows you to include newly staged changes. It doesn’t create a new commit; it replaces the previous one with a new version that includes the additional file. By default, Git opens your editor so you can confirm or modify the commit message. When you save and close the editor, Git completes the amendment and rewrites the commit.

Because the commit was replaced, the hash changes—this is expected and confirms that the history has been rewritten. For verification:

```bash
git log
```

The new hash confirms that the amendment succeeded and that the updated commit now represents the complete state of your intended first commit.

To inspect exactly what the new commit contains, you used:

```bash
git show
```

`git show` displays detailed information about the latest commit, including its metadata and the diff — the precise changes introduced by that commit. In this case, you would see `quotes_thursday.txt` listed as an added file, verifying that it’s now part of the original commit snapshot.

---

**Key Takeaways**

- The `--amend` flag is ideal for fixing small mistakes in your most recent commit, such as forgotten files or message typos.  
- A new commit hash means Git replaced the old commit — this is normal when rewriting history.  
- Avoid amending commits that have already been pushed to a shared repository unless you understand the implications and plan to force-push (`git push --force`).  
- Commands like `git log` and `git show` are invaluable for verifying the state and content of your commits.

After amending, your repository history is clean and consistent — it now looks exactly as if you never forgot the file in the first place.
