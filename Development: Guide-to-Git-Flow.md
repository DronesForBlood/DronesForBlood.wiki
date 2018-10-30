This guide will explain how to use git for working. It will follow the structure close to https://nvie.com/posts/a-successful-git-branching-model/. 

# NOTICE
Do never push to remove with -f or --force. This will potentially remove other peoples work with no way of reverting. 

# General Flow
To do some work on the project, follow the steps below. 

## Add issue
1. If an issue doesn't exists add it by going here: https://github.com/DronesForBlood/DronesForBlood/issues   
1a. Remember to give meaningful title and description, together with assigning and labeling it. 
2. If the issues is software move on to branch creation

## Branch Creation
Navigate to the repository in a terminal. Create a new branch by using the git commandline. Remember to give the branch a name that makes sense for the issue. 

**Always branch out from develop!**  
Remember to update your develop with latest changes first. Change to develop branch and pull latest from remote:
```
git checkout develop
git pull origin develop
```
Then make the new branch from develop base. 
```
git checkout -b branch_name develop
```
This will put you into the new branch good_name you just created. Now do some work, adding, deleting and editing files.   
To commit and push your changes to github use the command.
```
git add files_or_folders
```
If you are removing files please do it by using git:
```
git rm the_file
```

To see what files have been changed and staged you can run:
```
git status
```

To see edits since last commit use:
``` 
git diff
```

Then when everything is added to the commit, make the commit with a message that makes sense.
```
git commit -m "Added basic setup for groundcontrol software"
```
To push your changes to the remote use:
```
git push origin branch_name
```

## Merge features into develop
When you finish the work and the branch is finished and ready to get merged back into the develop branch.   

This is done by going to the repo: https://github.com/DronesForBlood/DronesForBlood and clicking on the "New pull request" button, which is to the right of the branch dropdown menu. 

Choose develop as base, and compare it with your own branch. Write a title for your merge and write a comment if needed. When done complete by clicking on "create pull request". 

Wait for the checks to be done on the following page(If they are implemented). When everything is passed and green it is ready to get merged. Tag your partner on this issue, if there is one, for a code review. When partner have approved request and you are sure there is no issues go ahead and merge, otherwise ask someone else to be certain. Asking is quicker than the work of untangling merges that goes wrong and isn't discovered until later.

When merge is done remember to delete the branch. This is done both remotely and locally. To delete it remotely you can use the button that appears after approving the merge, or run the following command:
```
git push -d origin branch_name
```

To delete it locally you can use:
```
git branch -d branch_name
``` 

# Stashing Changes
If you have made changes but want to discard them and go back to last commit use stash:
```
git stash
```
If you regret and want the work you stashed back, you can revert to a stash. First list stashes to find the stash you want to return to.
```
git stash list
```
Then return to that stash
```
git stash apply <stash_name>
```