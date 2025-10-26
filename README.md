# Git Kata 01: The Forgotten File

This repo is a hands-on Git exercise designed to teach you how to fix a common mistake: forgetting to include a file in your initial commit. Through this kata, you'll learn how to amend commits and maintain clean Git history.

## 📋 What's Included

This exercise contains three main files that guide you through the learning process:

### 📖 `scenario.md`
**Purpose:** Sets up the learning scenario and provides context for the challenge.

This file explains:
- The **situation**: You've created a `daily_quotes` project and made your first commit, but forgot to include `quotes_thursday.txt`
- The **goal**: Fix the oversight so the missing file appears as if it was always part of the original commit
- The **file structure** of your project
- **Difficulty level**: Easy (perfect for Git beginners)

**How to use:** Read this file first to understand what you're trying to accomplish before attempting the exercise.

### 💡 `solution.md`
**Purpose:** Provides step-by-step instructions for solving the challenge locally.

This file covers:
- How to initialize a Git repository
- Creating and committing the initial files
- Adding the forgotten file
- Using `git commit --amend` to rewrite history
- Verifying your changes with `git log` and `git show`

**How to use:** Reference this file if you get stuck or want to check your approach. Try working through the scenario yourself first, then consult this for guidance.

### 🌐 `solution-github.md`
**Purpose:** Extended version that includes working with remote repositories (GitHub).

This file includes everything from `solution.md` plus:
- Setting up a GitHub remote repository
- Pushing your initial commit to GitHub
- Handling the complications when amending commits that have already been pushed
- Using `git push --force` safely
- Understanding the implications of rewriting public history

**How to use:** Use this version if you want to practice the complete workflow including remote repositories, or if you've already pushed your commits to GitHub.

## 🚀 How to Use This Exercise

### Option 1: Local Practice (Recommended for beginners)
1. Read `scenario.md` to understand the challenge
2. Set up the scenario by following the initial steps
3. Try to solve it yourself using Git commands
4. Consult `solution.md` if you need help or want to verify your approach

### Option 2: Full GitHub Workflow
1. Read `scenario.md` to understand the challenge
2. Create a GitHub repository for this exercise
3. Follow the steps and try to solve the challenge
4. Use `solution-github.md` for guidance, especially for the remote repository aspects

### Option 3: Learning by Reading
If you prefer to understand the concepts before trying:
1. Read `scenario.md` for context
2. Read through `solution.md` or `solution-github.md` to understand the approach
3. Then try the exercise yourself to reinforce the learning

## 🎯 Learning Objectives

By completing this kata, you will learn:
- How to use `git commit --amend` to modify the most recent commit
- The difference between creating new commits vs. rewriting history
- How commit hashes change when you amend commits
- When and how to use `git push --force` safely
- Best practices for maintaining clean Git history
- The importance of `.gitignore` files

## ⚠️ Important Notes

- **Start Fresh**: If you've run through this exercise before, follow the cleanup steps in the solution files to start with a clean slate
- **Force Push Carefully**: The `--force` flag in Git can be dangerous in collaborative environments. This exercise teaches you when it's safe to use
- **Practice Environment**: This is a safe learning environment - feel free to experiment and make mistakes!

## 🔄 Reset Instructions

To restart the exercise:
```bash
rm -rf .git
rm quotes_thursday.txt  # if it exists
```

Then follow the initialization steps in your chosen solution file.

---

**Ready to start?** Open `scenario.md` and begin your Git journey! 🚀