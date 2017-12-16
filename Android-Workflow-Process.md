## This information is to inform everyone about the Android Workflow Process
_Android Workflow Process involves a certain flow of coding that allows everyone to be able to deliver their tasks much faster, productive, easy to follow and more informative._

### Procedure:

## Following a GitFlow
http://nvie.com/posts/a-successful-git-branching-model/

### Additional information on organizing a commit in a Pull Request
* git checkout my_branch
* git fetch -p && git pull
* git rebase -i origin/develop (squash if needed)
* (fix conflict if needed)
* git push --force

## How to Work on a new feature
1. Create a branch from develop that starts with "feature/" then the name of what are you going to do, e.g. "feature/update_login_api_call"
2. Once the branch has been created. Proceed on creating, updating, and applying the changes that you need to do on certain files.
3. Once the feature is done, add a javadoc comment on each and every method of the class that you have updated/added that explains what the method is doing.
4. Follow a proper test case and do a sanity test to verify that you have not broke anything while doing the whole implementation of this new feature.

## Working on a HotFix
1. Hotfix branches are created from the master branch. If the current production release is running live and there's a bug that has been encountered, and the develop branch is still unstable. We may need to branch off from master to a hotfix branch to be able to fix the problem.
2. When finished, the bugfix needs to be merged back into master, but also needs to be merged back into develop, in order to safeguard that the bugfix is included in the next release as well. This is completely similar to how release branches are finished.

## What I need to check before committing my work
1. As mentioned in previous steps, follow a proper test cases.
2. Though the proper test case may pass, proceed on verifying that the methods does not collide with other methods that may become a bug in the future.
3. Once the verification is complete, proceed on verifying the javadoc comments on the methods and add or update the javadoc if it is not updated.
4. Make sure to update every ticket that is related to the work that you have done.

## How to fix a bug `correctly` , what to check
1. Fixing a bug needs verifying the relation of a module and its function to the whole system. The user needs to reproduce the bug accordingly and conduct a test case of his own and see if it would come up with the same bug.
2. Once the bug has been verified, do a checking through the classes that is related to the module/bug, you may read the comments of every method(if they are updated). If they are not updated proceed on investigating what the method does.
3. Check the whole class and what they contribute to the whole class so you can have a proper standpoint on what's happening and why the bug is occurring.
4. Proceed on fixing the bug itself.
5. Add/Update the javadoc comments in each and every method of the class that is related to the bug.
6. Proceed on doing a sanity test and/or following test cases to make sure that the bug does not occur again and or to check if you have broke another function.
7. Make sure that every testing that you have conducted are successful. (Write down a note if you have to)

## How to check a bug
1. Analyze the problem and start asking `Why` questions about why is it happening, why is it like this, etc.
2. Then add a logger to be able to check if the datas are going smoothly.
3. Add a break point if you must.
4. Proceed on Re - doing some sanity test in order to reproduce the bug and to avoid other bugs that haven't been found yet.
5. Once you have confirmed the bug and was able to discover bug as well, write it down to note it.
6. Proceed on fixing.

## How to write a PR
1. If everything mentioned above is done, proceed on adding every files that you have updated.
2. Commit it by adding a summarized commit message. e.g. "Fixed login api call error".
3. Proceed on pushing the local branch that you created to the remote repository.
4. Once the process is done, proceed by creating a pull request in github remote repository.
5. Add a reviewer and assign the pull request to that reviewer.
6. Add a detailed description of the update/changes that you have made.
7. Proceed on creating the pull request.

## How to verify a PR
1. Once the PR is created, verify it by reading the description and it's title and check if it does make sense.
2. Once you are done verifying and checking, check the files that has been changed by the whole process.
3. Verify that there is no missing piece, if there is proceed back on "How to fix a bug `correctly` , what to check" steps.
4. Comment on the PR and add the link of the issue that is related to the pull request itself.
5. If you have any updates regarding the pull request, make sure to go through the additional information on organizing a pull request as stated above.

## What to verify in a PR
1. Check the file changed section to see the changes that has been made, use the view option to be able to have a clear view of the class.
2. Start asking `Why` questions to yourself with regards to the changes and to understand what's happening and what is the process within the whole class and not just the method itself and why it needs to be there/done.
3. Make sure that you have not missed a thing, if you do assign the PR to the reviewer and comment about the changes and link a ticket to it if you must.


