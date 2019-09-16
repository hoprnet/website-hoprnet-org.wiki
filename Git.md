# How we use Git

## Gitflow
We use the [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) pattern to have clean branches. In short, this means the following:
1. Development exclusively happens in feature branches that bear the title of the feature e.g. `cleanupCSS`.
2. Feature branches only get merged back to `develop` upon completion of the feature implementation.
3. When a release is ready, it gets merged from the `develop` into the `master` branch.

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

## Netlify
We use [Netlify](https://hoprnet.netlify.com/) (a higher performance GitHub pages alternative) to build a website. It also automatically builds a preview build for pull requests. This is helpful to review the result of some work before accidentally merge buggy changes.