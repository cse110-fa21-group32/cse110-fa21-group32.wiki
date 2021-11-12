## Branch
Create a new branch whenever you're working on a new edit you want to commit to main. Branches should be named with all lowercase and hyphens, example `branch-name`.

If you successfully merged the pull request from this branch, and have closed an issue, please remember to delete your branch. If you are still adding commits for your issue, you can continue to add commits to the same branch and then pull request and merge again.
```
// Create a new branch
git checkout -b [new-branch]

// Switch to existing branch
git checkout [existing-branch]
```
## Commit
**Make sure you update your `.gitignore` file appropriately before comitting.** We do not want to commit files that are part of installations such as `npm`'s `node_modules` directory.

**Make sure you ran your formatter and unit tests locally.** Our pipeline is designed to do these for you as well, but save yourself the hassle and check it locally first, since it's a lot faster!

**Make sure to pull from `main` before committing.** This way, you can minimize the amount of merge conflicts that will happen later if your branch was not up to date with `main`.
```
git pull origin main
```

Your issue title should be of the format `[Feature]: [Specific issue description]`. Your commit message for that issue should have the following format: `[Feature] - #[Issue Number] [Your description of the commit]`. Feel free to make local commits as often as you want! The smaller the chunks, the easier it is to undo them and keep track of your progress.
```
git commit -m "[Feature] - #[Issue Number] [Your description of the commit]"
```

After making your local commits, push your code to the remote branch you are working on.
```
git push origin [working-branch]
```

## Pull Request
To make a pull request, you first need to push your code to your working remote branch (not the `main` branch). After doing that, go to the "Pull Requests" tab at the top of github.com. Create a new pull request and attach your desired branch to the pull request. Feel free to add comments as you please, especially if you'd like the reviewers to look at something specific.

GitHub will not allow you to automatically merge your branch to main until you have passed our pipeline check **AND** gotten an approval from at least one reviewer. If you have done both of these things and you have a warning about a merge conflict, see the Merge Conflict section.

## Review
### Requesting a Review:
Every commit to main needs to be reviewed by at least ONE person. This person should be someone who is NOT assigned to the current issue and is preferably familiar with the general area of code you are working with (e.g. backend or frontend). You should also make sure everyone assigned to the same issue knows what's being committed and approves of the commit. Please include an @ in a comment under your pull request with your desired reviewer and/or notify them via Slack.

Review any feedback your reviewer leaves. This should be done primarily in the comments of the pull request. If you meet or talk externally on how to resolve the review comments, make sure to leave a note as to what you discussed and what you concluded in the comments.

After you are approved, you (the writer of the code) should merge the code into main so that the commit is attributed to your user.

### Reviewing a Commit:
If you are reviewing someone else's code, go to the "Pull Requests" section to find the pull request and then click "Add a review". Feel free to add general comments, inline comments, and remember to accept/reject the commit at the end.

As a reviewer, you should assess their code holistically, keeping some of (but not limited to) these questions in mind:
- Does the code look properly formatted?
- Is anything in the code confusing to a reader? Are more comments for clarification needed?
- Should the code be formatted differently? Maybe split up a function?
- Does the code seem to fulfill the task of the issue? Anything missing?
- Is there generally anything that looks like it could be problematic? Anything unnecessary?

For good documentation, remember to add and discuss your feedback in the comments of the pull request. If you meet or talk externally on how to resolve the review comments, make sure to leave a note as to what you discussed and what you concluded in the comments.

If you are unable to come to a resolution on a topic or think that it's a large decision to be made, please bring it up to another member of the team or even the entire group!

After approving a review, **DO NOT merge the code into main**. Notify the requester so that they can merge it and the commit will fall under their username.

## Pipeline Tests
If you fail any of the pipeline tests, GitHub will prevent you from being able to merge your pull requests. Fix your code so it is able to pass these tests properly, and then commit your updates once more.

**TBD:** more on how to look at the results of the pipeline tests.

## Merge Conflicts
If you have a merge conflict, remember to pull from main and resolve any conflicts locally. If you have issues resolving these conflicts, please discuss them with the person whose code you are in conflict with. You can find out more information by using ```git log [filename]``` to see the commit history, and then look at the corresponding issue. You can also go to the file in GitHub and look at its history.