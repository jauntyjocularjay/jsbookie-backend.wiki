`.PushMergeDeletePrune.sh`
```
#!/bin/sh
# To run the commands enter into shell:
# sh .PushMergeDeletePrune.sh

git config --global user.email "EMAIL"
git config --global user.name "USER_NAME"

# Push changes to Git
git push origin NAME_OF_BRANCH # NAME_OF_BRANCH

# Commit changes to git
git commit -a -m 'MESSAGE' # 'MESSAGE'

# Push changes to Git
git push origin NAME_OF_BRANCH # NAME_OF_BRANCH

# Merge into main:
git checkout main
git merge NAME_OF_BRANCH # NAME_OF_BRANCH

# Choose one
  # Return to the working branch
  git checkout NAME_OF_BRANCH # NAME_OF_BRANCH
  
  # Delete the working branch
  # git branch --delete NAME_OF_BRANCH # NAME_OF_BRANCH

# Prune outstanding branches
git remote prune origin

```