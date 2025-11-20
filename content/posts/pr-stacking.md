---
author: "Haran Rajkumar"
title: "How to stack PRs without graphite?"
date: "2025-09-22"
tags:
 - dev-productivity
 - git
 - stacking-prs
 - graphite
---


## What is PR stacking?
Stacked PRs are a series of dependent Pull Requests. For example, let's say you are implementing a new feature. You have two options.

### Option 1 - One large PR
```
main <- PR#1
```

### Option 2 - Stacked PRs
```
main <- PR #1 adds a database schema
PR #1 <- PR #2 (stacked on #1) adds API endpoints
PR #2 <- PR #3 (stacked on #2) adds frontend integration
```

Option 2 makes it easier to review. By making it easier to review, reviews are done faster and with higher accuracy.

https://x.com/girayozil/status/306836785739210752

All major tech companies to improve dev productivity. Read [this]( https://graphite.dev/blog/stacked-prs) to understand more deeply why stacking PRs is helpful.

## How to stack PRs in github (w/o graphite)
So, you've read about PR stacking and would like to stack them now. I'll show you how to easily stack PRs w/o need for any third part software.

### Setup
#### 1. Add git aliases
Add this to your alias to your git config `~/.gitconfig`
They add a few commands that make it easy to stack PRs and some rebase settings that make life easier.
```
[rebase]
    updateRefs = true
    autosquash = true

[alias]
    stack = "!f() { BRANCH=${1-HEAD}; MERGE_BASE=$(git merge-base-origin $BRANCH); git log --decorate-refs=refs/heads --simplify-by-decoration --pretty=format:\"%(decorate:prefix=,suffix=,tag=,separator=%n)\" $MERGE_BASE..$BRANCH; };f "
    push-stack = "!f() { BRANCH=${1-HEAD}; git stack $BRANCH | xargs -I {} git push --force-with-lease origin {}; };f"
    default-branch = "!git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@'"
    merge-base-origin = "!f() { git merge-base ${1-HEAD} origin/$(git default-branch); };f "
```
That's it! You are now ready to stack your first PRs. I'll explain what these commands do with examples in later sections of the article.



### Typical Workflow walkthrough
Let's say you are working on a ticket (feature-1), you would want to logically split into smaller PRs. An example split would be
- PR#1 - DB schema
- PR#2 - API additions
- PR#3 - frontend changes

You would stack your PRs as so
1. Checkout `feature-part-1` from `main`
1. Work on `feature-part-1`
1. You create pr#1 `feature-part-1` pointing to `main` (github cli cmd: `gh pr create --base main`)
1. Send pr#1 for review
1. Checkout `feature-part-2` from `feature-part-1`
1. Work on `feature-part-2`
1. Create pr#2 `feature-part-2` pointing to `feature-part-1` (github cli cmd: `gh pr create --base feature-part-1`)

Repeat steps 5-7 to continue stacking more PRs

As you finish a PR, you can send them out for review while you work on the next PR in the stack.

## Different scenarios and how to handle them
Now, I'll go over common scenarios and how to handle them.

If you stacked your PRs with the above workflow, you would have ended up with 3 prs like so.
```
main <- PR#1 <- PR#2 <- PR#3
```

### Scenario #1: PR#1 received a review which requires changes to be made
1. Checkout the pr on the top of the stack (in this case pr#3)
1. Make the necessary changes and commit
1. Open interactive rebase with `git rebase -i origin/main`
1. Move the commit just below the last commit before pr#2
1. Save and exit interactive rebase
1. Run `git push-stack`

### Scenario #2: New changes have been made to main
1. Checkout the pr on the top of the stack (in this case pr#3)
1. Fetch origin `git fetch --origin`
1. Now, rebase with `git rebase origin/main`
1. If there are any conflicts, the interactive rebase will stop and ask you to fix them before continuing with the rebase

### Scenario #3: PR#1 has been squashed and merged to main
1. Checkout the pr on the top of the stack (in this case pr#3)
1. Fetch origin `git fetch --origin`
1. Rebase with `git rebase feature-part-1 --onto origin/main`
  - We are rebasing with `feature-part-1` as that is the PR that just got merged
  - Don't need to run rebase with `-i`


### Scenario #4: Splitting a commit into different commits
Why? Sometimes you may want to split a commit to move those commits into different PRs.

1. git rebase -i origin/main
2. Mark the commits you want to split as `edit`
Now, the rebase will stop just after the first commit you marked as `edit`
3. git reset HEAD~ - this will reset the commit you want to split
4. Make the necessary changes and commit one by one
4. Once you are done, continue with the rebase by running `git rebase --continue`
