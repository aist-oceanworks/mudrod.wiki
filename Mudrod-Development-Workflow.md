# Mudrod Development HOWTO

# How to work with us on Github
The following is a recommended Mudrod Github workflow for collaborative software development:

##Creating a Pull Request
 1. create a local copy of the Mudrod repo ```git clone https://github.com/mudrod/mudrod.git```
 2. configure remotes on local - specify the Mudrod repo remote as 'upstream': ```git remote add upstream https://github.com/mudrod/mudrod.git```
 3. fetch the branches and their respective commits from the upstream repository: ```git fetch upstream```
 4. `master` is our main branch which should always be stable
 5. log an issue in the [mudrod issue tracker](https://github.com/mudrod/mudrod/issues).  Please use [labels](https://help.github.com/articles/applying-labels-to-issues-and-pull-requests/) to classify your issue. If you need a new label to be created then please state this in your issue description. 
 6. create a branch in your local repo which tracks master in upstream. The branch name should reflect the issue number you created above e.g. [MUDROD-1](https://github.com/mudrod/mudrod/issues/1) ```git checkout -b MUDROD-1 upstream/master```
 7. make the changes in your branch & commit - with commit message please! e.g. ```git commit -m "MUDROD-1 Initial code cleanup, remove generated files, add license header, format some files."```
 8. synchronize your changes with upstream: ```git push upstream MUDROD-1```
 9. now would be a good time to [format](https://github.com/mudrod/mudrod/blob/master/eclipse-codeformat.xml) (2 space indents please) if you intend to include it within your pull request.
 10. within GitHub, create a Pull Request from MUDROD-1 into master ... at this point, you might assign the Pull Request to someone else to check before merging

## Merging into Master Branch
 11. **COMMITTERS ONLY**: within GitHub, Merge the changes into master. Ensure that all builds and tests are passing.
 12. bring all those changes back into your local repo: ```git fetch upstream```
 13. rebase (don't 'pull' - because this creates another commit) changes on your branch: ```git rebase upstream/master```

(you might also want to rebase local/master too)
