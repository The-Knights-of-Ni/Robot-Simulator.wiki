When you want to begin work on a reasonably large new feature (a feature that is large enough that other people could make changes to main before you finish), create a new branch off main. Once you have completed the feature you can merge back into the main branch. If you want to make a small change you can just make it directly to the main branch.

Example using the command line:

To create and switch to a new branch, run

    git checkout -b new-feature master

Once you have a branch for this feature you can make whatever changes you want.
When you complete the feature and want to merge back into the main branch, you can run

    git checkout master
    git pull
    git merge new-feature
    git push

if there is a conflict, then the `git merge` will fail. You can see the conflicts with `git status`. When you open a conflicting files, git will have added some markers showing the conflicting parts. Once you have resolved the conflicts, you can add the file with `git add conflicting-file` and then commit.

When you are done with a branch, you can delete it with

    git branch -d new-feature