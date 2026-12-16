# We Are Distributed: Community Projects

This is where work done on [We Are Distributed](https://wearedistributed.org) community projects is kept.

A project is a real piece of We Are Distributed work, split into tasks. You take a seat on a task, do the work with a small squad, and send it in. An AI reviewer checks it against the task's criteria, a person at We Are Distributed approves it, and the approved work is merged here and stays on your record.

## You don't need to use GitHub

You take seats, talk to your squad and send your work on the We Are Distributed site, in [Community](https://wearedistributed.org/community). The site opens the pull request for you. If you've linked a GitHub account and chosen to sign your work, the merge is credited to you, so it shows on your GitHub profile.

Pull requests opened directly on GitHub aren't accepted. Only the We Are Distributed Projects app opens them.

## How it works

- **You choose.** Nobody is assigned a task, and no person has a deadline.
- **Dates belong to tasks.** Some tasks are needed by a date. If nobody finishes one in time, it goes back to the We Are Distributed team.
- **Criteria come first.** Every task lists what "done" means before anyone starts. The review checks your work against that list and asks two or three follow-up questions.
- **Approved means merged.** Work is complete when it has been approved and merged into `main`.

## Approval, the merge and your record

1. **The review.** When your squad sends a version, the AI reviewer checks it against each line of "It's done when". Things that can be counted are counted by the site, not estimated. If something is missing, the reviewer says which line and why, and may ask two or three questions.
2. **Approval.** A version that meets every line waits for a person at We Are Distributed. They approve it, or ask for changes with a short note that only your squad sees. After a note, send a new version.
3. **The merge.** The We Are Distributed Projects app merges an approved version into `main`. It merges exactly the version that was approved, and only when the checks on it are green. If anything is added to the pull request after the approval, the merge stops and the new version is reviewed first.
4. **Your record.** Once merged, the work is on the record of everyone who held a seat when that version was sent. Your record is private until you make it public. A public record shows your name, your level and your approved work, and gives you a link for your CV.

### Credit on GitHub

Commits here are made by the app, and nobody is named by default. You're credited on the merge commit (`Co-authored-by`) only if you have done both of these on the We Are Distributed site:

- linked your GitHub account from your record, and
- chosen "Show my name" on your seat for that task.

Linking reads your GitHub username and nothing else. You can unlink at any time; work already merged keeps the credit it was merged with.

### Levels

Levels show how much approved work you have behind you. They are status only and have no cash value, and a level is never taken away.

| Level | Approved tasks | Different projects | Tasks done in a squad of two or more | Months since your first approval |
| --- | --- | --- | --- | --- |
| 1 | 3 | 1 | 0 | 0 |
| 2 | 10 | 2 | 3 | 3 |
| 3 | 25 | 4 | 10 | 6 |
| 4 | 50 | 6 | 20 | 12 |
| 5 | 100 | 8 | 40 | 18 |

Each level needs every number in its row.

## What's in this repo

```text
projects/
  {project}/
    project.md                              the project and its tasks
    tasks/{task}/submissions/v{n}/          the work sent in for a task, one folder per version
```

- [The project file format](docs/project-file-format.md) explains `project.md`.
- Every pull request is checked automatically: markdown lint, a link check, a format check and a check on work sent in. See [the checks](docs/checks.md).

## This repo is public

Everything here can be read by anyone, so:

- You're anonymous unless you choose to sign your work.
- Don't put personal details in your work: yours or anyone else's.
- Don't include passwords, keys or anything from a private account.

## Ground rules

- Write from real experience. No invented stories, and no AI text passed off as your own words.
- No task asks for votes, reviews or anything a platform forbids.
- Be kind to your squad.
