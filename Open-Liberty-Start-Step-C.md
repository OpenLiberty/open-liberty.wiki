## DRAFT! NOT READY

* Overview [Liberty Start](Liberty-Start)
* [OL delivery process](Delivery-Process#the-delivery-process)releaseNeeded
* [CL delivery process](Delivery-Process#delivery-process-ws-cd-open)

# Welcome to the WAS Liberty Delivery Process page!

This page details a step by step, developer focused view of the code delivery process for WAS Liberty with **two repositories**.

**Ready to get started??**  Jump down to the [Delivery Process](#the-delivery-process) for a quick start, else read through whats changed in the next section.

## Whats new? - We now have two git repositories!
As of the **17.12 iteration**, we have two git repositories that hold our source code.  The **open-liberty** repository contains all the source code which is open sourced.  The **WS-CD-Open** repository still remains, but it will now only contain the closed source features that will remain proprietary.  

_How does this two workspace setup work?_

Basically you'll have two repos each with a corresponding Eclipse workspace.  You should have already set that up in the [Liberty Start](Liberty-Start) instructions.  The sync process below builds the open-liberty artifacts and then takes those artifacts from open-liberty and pushes them over into the WS-CD-Open workspace so that everything resolves for the complete product assembly. 

_What does this mean if I want to contribute to the open-liberty repository?_

This means that whatever you contribute will be out in the open for the world to see in a few weeks.  Therefore, make sure you write quality code and comments, and don't disclose anything that we wouldn't want the whole world to see.  Now would be a good time to read through the [IBM Open Source Participation Guidelines(OSPG)](https://w3-connections.ibm.com/wikis/home?lang=en-us#!/wiki/W783ba5fa6c1a_40b3_945a_07d0eb0115bd/page/OSPG) education if you skimmed past it in the Liberty-Start setup instructions.

_How do the split repositories change the Delivery process?_

The high-level process of developing, building, and reviewing stays pretty much the same, however the steps to do those tasks change slightly given the respective repository.  **The most important change is that you need to sync both repositories before you start working on a new issue**.  Also, things like **git issues and pull requests** are repository based - so you'll be doing those respective of which repo your making changes against.  Lastly, the open-liberty repo will not have any Pull Request references (ie linkages) to RTC defects since it will become open in the near future.

## Prerequisite
To do delivery work for either repo, you need to complete the following:

* Complete the [Liberty Start](Liberty-Start) instructions up through **Step C** to setup your Eclipse development environments for **both repositories**.
* Read and understand the overview for our [Build Pipeline](Build-Pipeline)
* Ensure you have taken the [IBM Open Source Participation Guidelines(OSPG)](https://w3-connections.ibm.com/wikis/home?lang=en-us#!/wiki/W783ba5fa6c1a_40b3_945a_07d0eb0115bd/page/OSPG) education.
* Next, follow the steps below for the repository where your issue exists.


## The Delivery Process
Complete these steps to deliver work to a given repo:
1. [Setup Prerequisite](#prerequisite)
2. [Sync up both repositories](#sync-up-both-repositories)
3. [Deliver an item to open-liberty](#delivery-process-open-liberty) 
4. [Deliver an item to WS-CD-Open](#delivery-process-ws-cd-open)

## Sync up both repositories

For now **(before we add Artifactory)** when you want to deliver something new, you will need perform a Gradle build & Ant ivyBuildLite target to sync to the latest from **BOTH** repositories:

**NOTE**: All **git** commands in the remainder of these steps are executed from a Git-Bash command window. Ensure that you've started your SSH agent:

```eval "$(ssh-agent -s)"```

1. If you've made a change in open-liberty (ie you created a feature branch to push up a new change) and are running a new local build with a different branch name, complete these steps:

   ```cd <your dev path>/libertyGit/open-liberty/dev```

   ```./gradlew cnf:initialize```

2. Sync to get the latest changes for **open-liberty** and run a Gradle build.
  
     ```cd <your dev path>/libertyGit/open-liberty```

     ```git checkout master```

     ```git pull```

     ```cd dev```

     ```./gradlew releaseNeeded```

(After you have been doing this successfully for a while try ```./gradlew --parallel releaseNeeded``` which speeds up certain common scenarios.)

3. Sync to get the latest changes for **WS-CD-Open** and run an ivyBuildLite.

     ```cd <your dev path>/libertyGit/WS-CD-Open```
  
     ```git checkout master```
   
     ```git pull```

     ```cd dev/ant_build```

     ```ant -f build-liberty.xml ivyBuildLite```

## Delivery Process [open-liberty]

A few words about the open-liberty delivery instructions.  These are somewhat cut-down from the existing WS-CD-Open process you'll see later on in this documentation.  We've been using git for several months now, and most developers now understand the concepts.  Thus these instructions are abbreviated.  If you want to know more information about a command or why your issuing a command, read through the WS-CD-Open steps - it still has all the same content with more details.

Follow these steps to deliver to the open-liberty repository:


* Step 1 : [Development [open-liberty] ](#step-1--development-open-liberty)
* Step 2 : [Pre-Integration [open-liberty] (optional)](#step-2--pre-integration-open-liberty-optional)
* Step 3 : [Pull Request [open-liberty] ](#step-3--pull-request-open-liberty)
* Step 4 : [Code Review [open-liberty] ](#step-4--code-review-open-liberty)
* Step 5 : [Move on to the next issue as needed](#step-5-move-on-to-the-next-issue-as-needed-open-liberty-or-ws-cd-open)
* Step 6 : [Wait For Pull Request to be Merged To Master](#step-6-wait-for-pull-request-to-be-merged-to-master-open-liberty-or-ws-cd-open)
* Step 7 : [Clean-up and move to the next issue/defect](#step-7-clean-up-your-workspace-open-liberty-or-ws-cd-open)

### Step 1 : Development [open-liberty]

Similar to WS-CD-Open, we're going to open an issue, however in open-liberty **WE DONT #LINK TO AN RTC DEFECT!**.  Instead you must manually copy the open-liberty pull request URL into the RTC defect (assuming the defect is related to a build defect).  This gives us an audit trail internally. 

So create your issue in the open-liberty repo, create a feature branch on your local, code up your changes on your local, add your changes to a commit, and then lastly push them up to your remote fork. 

1. Open a [new GitHub issue in open-liberty](https://github.com/OpenLiberty/open-liberty/issues/new) that represents the change you need to make to the source code.  **Keep in mind, the world can see this...**
2. Make sure you've sync'd both of your repositories with the instructions above.
3. Create a new feature branch to contain your code.

    ```git checkout -b <issue_number>-<short_name>```

    ```git push --set-upstream```

4. Make your development code changes as you normally would within the Eclipse workspace.  Where did buildLite go??  Its gone - use Gradle to run your builds in the open-liberty repository!


NOTE: because 3rd party bundles have now moved to another database, you will need to set up access to that database by following the instructions here: [Gradle Build changes to use Artifactory](Gradle-Build-changes-to-use-Artifactory) .... after which you can ....


    ```./gradlew cnf:initialize``` **Initialize to the new branch**

    ```./gradlew releaseNeeded``` **Runs a build**

   To run test buckets in open-liberty:

    ```./gradlew test``` **Runs all the tests in the repo**

    ```./gradlew --no-daemon <package name>:test -debug``` **Runs only the specified package in debug mode**

5. Once happy with your changes and they build successfully on your local machine, you must commit the changes to your local branch. 

    ```git add <the file you changed goes here> ```

    ```git commit```

    ```<Enter your commit message>```  **By default this opens up the vi editor.  Hit 'i' to go into insert mode and type up your issue description. When completed with your changes, hit the Esc button and then':wq' to write and quit.**

6. At this point, you will want to ensure your branch has "caught up to master" to ensure you will merge cleanly. The first step is to fetch all the new stuff that's been delivered to `origin`.

      ```git fetch origin```

7. Now you have the choice of doing a rebase or merging `master` into your branch. (Let's do a rebase.)

      ```git rebase origin/master```

  This could result in conflicts which you must resolve in order to continue the rebase. If you don't encounter any merge  conflicts, then jump to **Task 11** below else continue on to **Task 8** if you have conflicts.

8. Once you have modified the conflicting files, you must re-stage those files to resolve the conflict.

      ```git add <path to files with resolved conflicts>```

 - This will add each of the files you had to modify to the staging area.
 - This is how you tell Git that you have resolved the conflict.

9. Once you have resolved the conflict, the following will allow the rebase to continue:

      ```git rebase --continue```

10. If your branch has multiple commits you may hit another conflict in a later commit.  At this point you repeat the commands to resolve the conflict and keep running `rebase --continue` until it has finished successfully. [Here is a good article on merge conflicts](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/)

11. Lastly, you must push the local branch to your fork (using the `-f` option to force the rewritten commits to be pushed - this will be necessary if you already pushed some commits to this branch on your fork before you did the rebase) via this command:

      ```git push -f```

### Step 2 : Pre-Integration [open-liberty] (optional)

**The open-liberty Pre-Integration step is an OPTIONAL step**.  This is just a personal build on an EBC machine. Its here if you need it(for example, to run just a subset of buckets to save some build time when things aren't working properly with your changes), else you can request a build during the pull request you submit.

1. Go to one of the EBC build pages below (use the one with least traffic), and click build request icon (middle icon in upper right corner of browser). 
 * [Liberty Personal Build - EBC](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_IQRVkGV1EeaugeK15nw0Xw)
 * [Liberty Personal Build - EBC 2](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_NzLdELuvEeagX9uhHryupg)
 * [Liberty Personal Build - EBC 3](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_dioYgLuvEeagX9uhHryupg)
2. Update the **git.laos.clone.checkout.branch** build property with your branch name. Example, 42-fixTypo.
3. Update the **git.laos.clone.repository.username** build property to the GHE user name appearing in the URL of your per7onal fork.  i.e, if your repository is git@github.ibm.com:**your-username**/open-liberty.git then just enter **your-username**.
4. Update the **git.clone.checkout.branch** to "master", **CAUTION:** Changing this to any other branch will not provide a valid personal build to approve a Pull Request for delivery. Changes delivered to either repo need to function independently of eachother. 
5. Update the **git.clone.repository.username*** to "was-liberty" unless as stated in the previous step you need your own remote fork and branch.
6. Optional.  Add **buildRequesterUserId** property with your intranet id as the value.  Helps you find your build.
7. Click the Submit button at the bottom lower right of the page.
8. Monitor the Build as it runs and is tracked in RTC.  Once completed, ensure you have good results based on your code changes.
9. Repeat the steps above to request new builds as necessary until you are happy with your changes.

### Step 3 : Pull Request [open-liberty]

1. Create a pull request against open-liberty/integration branch.
2. Add a comment to your pull request like the following, but instead of 123, use the GIT issue number that this pull request is fixing:

    ```fixes #123```

  - Note that adding the above comment will cause the issue to close when the PR is merged.
  - In some cases this may be undesirable (either you want to close the issue yourself, or there are multiple PRs that need to be merged before the issue is resolved), in which case at least add a comment explaining that this PR is related to the issue, similar to:

    ```for #123```
3. If this is a defect related to an RTC defect, manually copy the Pull request URL into the RTC defect.  This gives us an internal audit trail for changes on the open-liberty side.
4. Request a build for your changes by adding a comment with #build (or #get-funky if you are feeling brave).

### Step 4 : Code Review [open-liberty]

1. Ping a co-worker and have them review your changes.  
2. Make any changes that are needed and re-submit a new build (#build in the PR or run a personal build) to ensure you didnt break anything.
3. When all the changes are working properly, merge the PR into open-liberty/integration.

Move on to **Steps [5](#step-5-move-on-to-the-next-issue-as-needed-open-liberty-or-ws-cd-open), [6](#step-6-wait-for-pull-request-to-be-merged-to-master-open-liberty-or-ws-cd-open), and [7](#step-7-clean-up-your-workspace-open-liberty-or-ws-cd-open)** below to clean up and move on to the next issue.

## Delivery Process [WS-CD-Open]


Follow these steps to deliver to the WS-CD-Open repository:

* Step 1 : [Development [WS-CD-Open] ](#step-1-development-ws-cd-open)
* Step 2 : [Pre-Integration [WS-CD-Open] (optional)](#step-2-pre-integration-ws-cd-open-optional---not-needed-if-you-have-a-pr)
* Step 3 : [Review / Standards [WS-CD-Open] ](#step-3-review--standards-ws-cd-open)
* Step 4 : [Pass to Reviewer [WS-CD-Open] ](#step-4-pass-to-reviewer-ws-cd-open)
* Step 5 : [Move on to the next issue as needed](#step-5-move-on-to-the-next-issue-as-needed-open-liberty-or-ws-cd-open)
* Step 6 : [Wait For Pull Request to be Merged To Master](#step-6-wait-for-pull-request-to-be-merged-to-master-open-liberty-or-ws-cd-open)
* Step 7 : [Clean-up and move to the next issue/defect](#step-7-clean-up-your-workspace-open-liberty-or-ws-cd-open)

### Step 1: Development [WS-CD-Open]

The following Development tasks should be performed to create an issue for your defect, create a branch to store your code changes, and finally push your code changes to your remote fork. 

At this point, there should be a defect opened within RTC that you need to fix.  If there is not one, then go open one via the normal RTC process of creating a defect.  The lifecycle of the RTC defect should flow through the following **NEW** states added to RTC:  **Open -> Start Working in GHE -> In Progress in GHE -> Work in GHE completed -> Closed in GHE**.  When you close the Git issue that is linked to the RTC defect, **Git will automatically move the RTC defect from 'In Progress in GHE' to 'Closed in GHE'** thus closing it out.  If you happen to not have the defect in 'Start Working in GHE' state at the time the Git issue is closed, then you can manually move the RTC defect through this process to close it out.

**NOTE**: All **git** commands in the remainder of these steps are executed from a Git-Bash command window. Ensure that you've started your SSH agent:

```eval "$(ssh-agent -s)"```

1. Open a [new GitHub issue](https://github.ibm.com/was-liberty/WS-CD-Open/issues/new) that represents the delivery Work Item in RTC.  **NOTE:** Defects, Stories and Features remain in RTC for planning/tracking purposes until further notice. Here is a [flowchart](Mapping-of-RTC-WorkItems-to-GitHub-Issues) mapping RTC Work items to GitHub issues.  **Make sure to save the issue, before moving to Step 2 (the linking of the GIT issue to an RTC defect only works in comments made after the initial creation of the issue).**  An example of creating an issue can be found in [Issue 188](https://github.ibm.com/was-liberty/WS-CD-Open/issues/188).
2. The RTC defect needs to be linked to/from a GitHub issue, thus you must create this linkage by editing the newly created GitHub issue, and adding the following comment:

      ```#link <RTC task id>```

 - NOTE: If you should accidentally link to the wrong RTC task id, unlink and then link again:

      ```#unlink <RTC task id>```

  ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/LinkIssueToRTCDefect.png)

3. Refresh your local code base (for the respective repo) by running the following commands (**If you've just done this from the instructions above then skip this step**):

   ```git checkout master```  
     
   ```git pull```  
       
   ```git push```              

4. Create a new feature branch to contain your code by running the commands below. The branch name uses a convention \<issue id\>-\<short name\> to help you and others keep track of what the branch is for. (Short names cannot contain spaces.) Often times you will have several active branches at the same time. This convention helps quickly identify what the branch is for. So for example, we'll utilize 42 as the issue id, and "fixTypo" as the short name (**42-fixTypo**). The `checkout` command with the `-b` option will create and checkout the new branch `42-fixTypo` you are creating in one command. The branch `42-fixTypo` is now pointing to the tip of `master`. By default, the push command will push the current branch checked out (`42-fixTypo`) to your fork remote. The `--set-upstream` option indicates that the remote repository you are pushing to (your fork) should also be used by default when you perform a pull command for the new branch `42-fixTypo`. This is **optional**, and in many cases is not needed when dealing with a personal fork repository because typically fork repositories are only contributed to by a single developer, so there is no need to pull in updates from the forked repository. Remember to replace \<issue id\> and \<short name\>in the command below. 

      ```git checkout -b <issue_number>-<short_name>```

      ```git push --set-upstream```

5. Make your development code changes as your normally would inside of Eclipse. The typical work flow goes something like this (the steps will be explained in more detail below):
   1. Make usual changes (edit files, add projects, delete things, run tests, etc.)
   2. Stage changes
   3. Commit changes
   4. Re-iterate as needed

 **NOTE**: Make sure you are always on your feature branch when making a change. If you ever ```git checkout``` again and switch branches, let's say to update `master`, you must always switch back to your feature branch with ```git checkout <issue_number>-<short_name>```. If you are juggling multiple GitHub issues at once, you will need to learn how to navigate effectively between branches and think of them like changesets. Your current branch is always shown on the cmd line in parenthesis, or can be viewed using the `git branch` command, where your current branch will be denoted by an asterisk (`*`).

6. The following command will show all of the files that have been changed.   It will be important that you either add and commit these in the next steps or stash them so they do not interfere. 

  ```git status```
 
7. Once you are happy with your development changes and they build successfully on your local machine, you must commit your changes to the local branch you created above. For each file you changed/added/etc, you must do a **git add** to stage those changes, followed by **git commit** to commit those changes to your local repository. See more information about adding multiple files with a single command in the [git-add](https://git-scm.com/docs/git-add) documentation.

 **NOTE:** Instead of using the `git add` command in Git Bash, you can alternatively select the files within Eclipse, right click and select Team -> Add to Index.

 Continuing with our **"42-fixTypo"** example, the `git commit` command will create a commit record in your local repository in the branch `42-fixTypo`. Commits have associated messages that are very similar to RTC changeset comments.

 When you run **git commit**, git will open an editor for you to write your commit message. Write your commit message and then save and close the editor to complete your commit.

 **Best practice** is to write your commit message like this:

 ```
Issue #42: a short (50 char) description of the change

A longer of description of the change, detailing what you were fixing or adding
and what you changed.

This can continue over multiple paragraphs as required to provide sufficient
detail to make your change understandable to someone who is looking back at the
history of the code.
 ```

 The **short description** is important because this is what will show up if you view the history for a file in Github or eclipse, or if you use `git log --oneline`. Keeping it short makes it easier to read the commit history when you're looking back at all the changes to a file. Github will also turn `#42` into a link back to the issue.

 Also remember that when you look back at the history, the commit message is all that you
see. Although you can use the issue number to follow back to GHE or RTC, it's much
easier and quicker if the commit message includes sufficient detail to explain the change
and why it was made

 In the occasional instance where you *only need the short headline*, you can also provide it on the command line like this: `git commit -m "Issue #42: fix typo in message"`

 Summary of the three steps above:

  ```git add <the file you changed goes here> ```

  ```git commit``` (optionally suffix this with ```--amend``` if this is your 12th attempt at modifying one file :-) )

  ```<Enter your commit message>```

8. At this point, you will want to ensure your branch has "caught up to master" to ensure you will merge cleanly. The first step is to fetch all the new stuff that's been delivered to `origin`.

      ```git fetch origin```

 - This fetches the commits from `origin` for all branches. This will **NOT** modify your current branch you have checked out.
 - A fetch downloads all the objects and metadata from the target repository (`origin` here) and will incorporate all of that data into your local `.git` directory (which, remember, **is** your local repository).

9. Now you have the choice of doing a rebase or merging `master` into your branch. (Let's do a rebase.)

      ```git rebase origin/master```

 - This will attempt to rebase the current branch checked out (your feature branch) on top of your copy of the `master` branch from the main repository (`origin`).
   - **Note:** Technically this will rebase your feature branch on top of the latest code in `origin/master` **that your local repository knows about** (hence why we said "your copy of the `master` branch" earlier). Since we just did a `git fetch origin` in the previous step, the copy of `origin/master` that your local repository knows about has been updated to include all of the latest code that's in the `master` branch on the `origin` server, meaning your `origin/master` copy is perfectly in sync with the `origin` server. But say you hadn't run the `git fetch` command for a couple days, or even weeks. If you issued this rebase command, Git **would not** go out on the network and grab the latest code from the `master` branch in the `origin` server and rebase your branch on top of it. Instead, Git would still rebase your branch on top of your copy of `origin/master`, however your copy of `origin/master` would be the days- or weeks-old version of the `master` branch.

 This could result in conflicts which you must resolve in order to continue the rebase. If you don't encounter any merge conflicts, then jump to **Task 13** below. **Ignore the command line instructions GHE suggests for solving merge conflicts**. Typically using eGit from within the Eclipse workspace is the best approach to resolving the conflict. You're more than welcome, and encouraged, to find the merge tool that meets your needs. Whether that's using eGit within Eclipse, Meld, `vi`, or anything else you choose doesn't matter. Whatever works best for you for resolving merges will be fine.

 **Note:** Always remember that `git status` is your friend when it comes to determining where you are and what Git thinks is going on. Running a `git status` command when there are merge conflicts will show you which files require merging. These are usually manifested as files in the "modified" section of the `git status` output and will say something like `both modified`.

10. Once you have modified the conflicting files, you must re-stage those files to resolve the conflict.

      ```git add <path to files with resolved conflicts>```

 - This will add each of the files you had to modify to the staging area.
 - This is how you tell Git that you have resolved the conflict.

11. Once you have resolved the conflict, the following will allow the rebase to continue:

      ```git rebase --continue```

12. If your branch has multiple commits you may hit another conflict in a later commit.  At this point you repeat the commands to resolve the conflict and keep running `rebase --continue` until it has finished successfully. [Here is a good article on merge conflicts](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/)

13. Lastly, you must push the local branch to your fork (using the `-f` option to force the rewritten commits to be pushed - this will be necessary if you already pushed some commits to this branch on your fork before you did the rebase) via this command:

      ```git push -f```

**NOTE**: Make sure you are on your feature branch before pushing. Your current branch is always shown on the cmd line in parenthesis. If you have been accidentally working and pushing changes on a different branch like `master`, when you get to GitHub and try to make a pull request against your feature branch, it will show no changes detected (which would make sense if you didn't actually push all those commits to your feature branch). If you have accidentally committed to master instead of your feature branch, you will need to migrate your commit over to your feature branch. The following steps are only for if you have 1 extra commit on master:

```git checkout <issue_number>-<short_name>``` (move to your feature branch)

```git cherry-pick master``` (copy last commit on master to current branch)

```git branch -f master master^``` (move your master branch ref down so it drops the commit)

Once the right commit is added to your feature branch, you can push as you normally would.

If you have accidentally committed multiple times to `master`, you will need to look up how to cherry-pick multiple commits 

If you've already pushed your feature branch to your fork earlier, you have to push with the `-f` option to replace the branch on the remote fork.

### Step 2: Pre Integration [WS-CD-Open] (optional - not needed if you have a PR)

**The Pre-Integration step is an OPTIONAL step**.  You can skip this step if you want to start a build with a PR and continue to **Step 3** as the pull request generates a build against the Integration branch with your changes.  If you encounter build issues within the Integration build, you should come back to this step and run a build against your personal remote fork of master to work through any issues.

The following Pre-Integration tasks should be performed to complete a successful Open Liberty EBC build (in RTC terms, a Personal Build - this is just a build with the user's new branch against the user's fork of master).

Keep in mind this is a little different than it was in RTC. At pull request time, changes will automatically have a personal build created for them. Why would you want one now? Maybe if there are sweeping changes that need to be verified against the known-good baseline of the remote fork. Making sure subtle failures are not because of other less-tested changes in the in flux integration stream, etc. Ultimately it's information for **you** to verify that **your** changes are good enough to be reviewed, run through a pre-integration build, and merged into the stream.

1. Go to one of the EBC build pages below (use the one with least traffic), and request a new build (middle icon in upper right corner of browser). 
 * [Liberty Personal Build - EBC](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_IQRVkGV1EeaugeK15nw0Xw)
 * [Liberty Personal Build - EBC 2](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_NzLdELuvEeagX9uhHryupg)
 * [Liberty Personal Build - EBC 3](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_dioYgLuvEeagX9uhHryupg)
2. Update the **git.clone.checkout.branch** Build Property with your branch name. Example 42-fixTypo.
3. Update the **git.clone.repository.username** Build Property to the GHE user name appearing in the URL of your personal fork.  i.e, if your repository is git@github.ibm.com:**your-username**/WS-CD-Open.git then just enter **your-username**.
4. Update the **git.laos.clone.checkout.branch** to "master", **CAUTION:** Changing this to any other branch will not provide a valid personal build to approve a Pull Request for delivery. Changes delivered to either repo need to function independently of eachother.
5. Update the **git.laos.clone.repository.username** to "OpenLiberty" unless as stated in the previous step you need your own remote fork and branch.
6. Optional.  Add **buildRequesterUserId** property with your intranet id as the value.  Helps you find your build.
7. Click the Submit button at the bottom lower right of the page.
8. Monitor the Build as it runs and is tracked in RTC.  Once completed, ensure you have good results based on your code changes.
9. Repeat **Tasks 1 and 2** as necessary until you are happy with your changes.

Optionally, when a pull request has not been made, add properties **buildLabelPrefix** and **buildRequesterUserId** to have the build be labelled with your user name.

An example pull request can be found under [Issue 191](https://github.ibm.com/was-liberty/WS-CD-Open/pull/191).

### Step 3: Review / Standards [WS-CD-Open]

The following Review tasks should be completed to ensure compliance with Rosie-like standards.

**NOTE:** This process can be done in parallel to step 2 (requesting a pre-integration build).

1. Create pull request on was-liberty/WS-CD-Open/integration branch (from personal fork-branch)
 - Navigate to your personal fork branch: github.ibm.com/**your.username**/WS-CD-Open.
 - Click the **New pull request** button. (obviously wthere won't actually be a "New Pull Reqest" button so chose something and hope for the best - isn't this wonderful?)
 - Select **base** as **integration** (should be the default).
 - Select **compare** as **your branch with changes**.
 - Provide a meaningful description. If this PR is for an Issue, be sure to properly cross-link Issues, PRs and RTC work items, use the following syntax in your Issues / PRs:
 -  - *Fixes #12345* - indicates that this PR fixes Issue 12345, creates a nice link and will automatically close Issue when PR is merged
 -  - *For issue #12345* - indicates and links the PR to the Issue only (no auto close)
 -  - *#link 12345* - links the Issue or PR (via Rosie) to the RTC work item 12345. #link is something we added and is not native to GitHub
Establishing these links helps others understand what you’ve done and how they relate. You can link to multiple things as well, its a many to many relationship

 - Click **Create pull request** button.
   ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/CreatePullRequestSettings.png)

2. Once the Pull Request is open, you will first want to add a link comment back to the original issue(for example the code issue is #170 and the pull request that gets generated is issue #173).  Thus you add a comment to the pull request issue #173 with a comment of 'pull request for #170' linking it back to original issue where the code was changed.
  ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/PullRequestLinkToCodeDefect.png)



2. The Pull Request will need a personal build to verify that it did not regress any existing function. To have a build started for you, either put in the pull request description at creation or as a comment "#build" to have Rosie start a build of the exact code in your branch in your remote fork.
You can put the #build tag in either:
 * The pull request description when you open it. This scenario results in directing build to download the code from the "refs/pull/<pr#>/merge" branch of the was-liberty/WS-CD-Open repository.
 * The pull request comment after it's already created. The resulting build will download code from the HEAD branch on your fork (e.g., fixFor1234-branch from bobbym/WS-CD-Open)
 * You can also specify the spawn.fullfat.buckets property with any of the build request trigger keywords. You set the value and Rosie should detect that custom value and pass it along to the build request. Note that spawn.fullfat.buckets customization is only possible when you request a build. Please understand how this build property works and use with caution.

3. A "Rosie" Code review checklist comment is added to the pull request issue (Example #173).
  ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/RosieCodeReviewCheckList.png)
4. Answer the review checklist questions (based on code analysis)
5. Open an APAR defect if the change is against product code (link provided within issue)
 * If you have an **existing APAR Work Item in RTC**, add a comment with `#link <RTC APAR WI Number>` to link the APAR Work Item with the issue, otherwise see the next instructions on how to create an APAR Work item.
 * Based on answers to the code review questions, a link to the new Rosie UI will be added to the issue.
   ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/RosieAPARLink.png)
 * Click this link and follow the instructions to provide information regarding opening up the APAR defect.  The two textfields highlighted in red are required.
   ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/RosieAPARQuestions_1.png)
   ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/RosieAPARQuestions_2.png)
  * After the APAR defect is saved, it will be linked to the Git Issue. Make sure the APAR Work Item is shown under the gitlinker comment otherwise it would not be included in the fix list.
 * For more information see [handling APARs](https://w3-connections.ibm.com/wikis/home?lang=en#!/wiki/WASL3/page/Handling%20APARs)
6. If any Message, NLS or legal files are detected the relevant teams will be notified (@mentioned) in the Pull Request so that they can review it.
7. If @was-liberty/ID or @was-liberty/L2 teams are notified - they will assign reviewers, and after the review will attach a GitHub label "ID_Reviewed"  and "L2_Reviewed". **If you are sure no ID review is required - please add the "ID Review Not Needed" label to inform the ID team.**
8. Add comments for any test changes detected (or not why?)
9. Finally confirm build completed and tests ran (is complete, ran all tests, child builds completed, etc.).  **NOTE:**  A link to the build will be added to the pull request issue automatically.

  ![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/images/IntegrationBuildURLInPullRequest.png)

### Step 4: Pass to Reviewer [WS-CD-Open]

The following Reviewer tasks should be completed by a colleague / team member to review the code changes, merge the changes into the Integration branch.  The continuous builds will periodically launch, and when green, will automatically merge the commits to master.

1. Wait for personal build to complete.
2. Assign pull request to reviewer. (Add them under "Assignees" area on right hand side of page.)(Optionally assign to reviewer immediately, if they're willing to wait for build results. Ultimately it's up to them to determine the build is good enough to deliver.)
3. **Update** We now have GH Reviews, and the assigned reviewer can approve or ask for more changes.  The originator can perform the merge only after the review was approved. (and the review must be done by anyone other than the originator. If more changes are needed, the Originator can utilize [this process](https://github.ibm.com/was-liberty/WS-CD-Open/wiki/Common%20developer%20tasks%20explained%20%28in%20Git%29#updating-my-pull-request-with-changes-after-a-review) to make updates to their branch and automatically kick off a new pull request.
5. Either the Assignee or the Originator can merge the code once the review is complete, by clicking the 'merge' button in the pull request.  If the merge cannot be performed automatically, see the NOTE at the bottom of this section.  If the Assignee does the merge, they should @mention the originator when complete
6. Originator verifies after continuous build complete, and pushed to master. There are a few ways to do this:
  * Use the command listed in [Wait for pull request to be merged to master](#step-5-wait-for-pull-request-to-be-merged-to-master)
  * You can look at the [integration branch](https://github.ibm.com/was-liberty/WS-CD-Open/tree/integration) to see if the commits only exist there. In other words, master will have less commits than integration thus indicating your new branch/commit is not there.
  * Another is finding your delivery branch and checking to see if it's still ahead of master. Update your fork with a pull/push. Navigate to github.ibm.com/**your-user-id**/WS-CD-Open/branches and look at the branches listed. There is a graphic that shows how many commits behind or ahead that branch is. If it is zero commits ahead, then it is merged to master.
7. Originator ensures PR is closed.  If the PR is reporting at status of "Merged", then the PR has been merged and is closed.

**NOTE**: If at any time the pull request can't be auto merged because GHE detects merge conflicts with the integration branch, aka this:
![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/integration/images/mergeconflicts.png )

the reviewer should inform the originator to update the pull request with a merge solving the conflicts.

**Ignore the command line instructions GHE suggests for solving merge conflicts instead do this:**

1. Update you local history of the project

       ```git fetch --all```

2. Make sure you are on your pull request branch

       ```git checkout <issue_number>-<short_name>```

3. Pull in the changes to integration and rebase your commit on top

      ```git rebase origin/integration```

 + This will result in merge conflicts and the rebase will complain:
![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/integration/images/mergeconflictexample1.png  )
 + You will now be put into merging mode
4. Handle the merge conflicts
 * Find out what files need to be merged

       ```git status```

 * They will show up as "Unmerged Paths, if you forget you can `git status` again later"
![](https://github.ibm.com/was-liberty/WS-CD-Open/blob/integration/images/mergeconflictexample2.png  )
 * fruits.txt in my example
 * Now you must manually merge these files
5. Tell git you have finished handling the merge

    ```git add <file-path>``` (each file that appeared as "Unmerged Paths")

    ```git status``` (make sure these files turned green and labeled as "Changes To Be Committed")

6. Continue with the rebase (Once all merged files are added)

       ```git rebase --continue```

7. If the rebase finishes with no problems, you can update your PR branch

       ```git push -f```

8. The pull request should stop complaining about a merge issue and a new Personal Build should automatically be requested

### Step 5: Move on to the next issue as needed [open-liberty OR WS-CD-Open]

1. Bring your fork master branch up to date with the respective main repository.

     ```cd /<your respective repo>/```

     ```git checkout master```

     ```git pull```

     ```git push```

2. You can move on to the next issue now. There's no need to wait for anything to be merged, all of that happens in parallel. If for some less common reason you do need to work directly on top of the code you just now delivered, you can create your new branch to do that and rebase on the integration stream.

     ```git rebase origin/integration```

### Step 6: Wait For Pull Request to be Merged To Master [open-liberty OR WS-CD-Open]

Wait until your pull request has been merged to master before continuing to verification. Easy steps to find out if your commit is in master for the respective repository:

   ```cd /<your respective repo>/```

   ```git fetch --all```

   ```git log origin/master --author=<your username> --no-merges --since=20days```

This command shows all your commits in master for the last 20 days (excluding any colleague pull requests you have done). If your commit for the original issue shows up here, your changes are now in master.

### Step 7: Clean-up your workspace [open-liberty OR WS-CD-Open]

After your pull request has been merged **to master** you should perform the following steps. **If your code changes have only made it into the integration branch, DO NOT perform these steps yet!:**

1. Close out the Git Issue if your working in either repo. **If your working in WS-CD-Open with a linked RTC defect** then ensure your RTC defect is in 'In Progress in GHE' state in RTC, and close the GitHub issue.  This will also close out the RTC defect automatically for you. If your defect is in the wrong state in RTC (ex, Open, or Debugging) and you close the Git issue, you can manually close the RTC defect.  **KNOWN BUG:** If your defect is not in one of the GHE states in RTC, you can manually move it to Stop Working -> Open and then you should see and be able to select 'Start Working in GHE' from the pick list.

2. (optional) Delete your local branch.  (Use 'git branch -a' to see all branches if needed)

     ```cd /<your respective repo>/```

     ```git branch -d <branch name>```

     ```git push my_fork :<branch name>```

     ```git branch -a``` (ensure the branch is deleted)

**NOTE:** The push command for deleting the branch uses the colon (:) to indicate the branch should be deleted on the fork. Now you can create a new feature branch to work on something new.

* Overview [Liberty Start](Liberty-Start)