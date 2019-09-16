# Tips & Tricks

## Test merge before merging to master

Assume there is a feature branch called `featureXYZ`. Merging this feature branch back to the `master` branch (or another important branch which is used by several people) might cause annoying merge conflicts. Therefore, it is a good idea to test if the merge would work out by doing a simulation on a `masterCopy` branch before merging with the real `master` branch.

1. Checkout latest master branch
```
git checkout master
git pull
```
2. Create a clone of master into a new branch called `masterCopy`
```
git checkout -b masterCopy
```
3. Test if the merge with the copy of the master branch works (no merge conflicts)
```
git merge featureXYZ
```
4. If all worked out, the changes can be merged into the actual master (if there were merge conflicts it is a good idea to resolve them in the `featureXYZ` branch, then do another test before merging into the real `master` branch)
```
git checkout master
git merge featureXYZ
```
5. Finally delete all merged branches and push to GitHub
```
git branch -D featureXYZ masterCopy
git push
```
6. If the feature branch was pushed to GitHub then it should also be deleted via the UI (the `masterCopy` branch is just for super temporary testing and should not get pushed to GitHub).