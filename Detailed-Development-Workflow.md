## Basic Workflow
* [Create an issue](#create-an-issue)
* [Create a new feature branch from `main`](#create-a-new-feature-branch-from-main)
* [Make changes](#make-changes)
  * [Activate the development environment](#activate-the-development-environment)
  * [Modify the code](#modify-the-code)
  * [Write tests and documentation](#write-tests-and-documentation)
  * [Run the tests locally](#run-the-tests-locally)
  * [Build the documentation locally](#build-the-documentation-locally)
  * [Validate the workflow locally](#validate-the-workflow-locally)
  * [Commit the code changes](#commit-the-code-changes)
* [Create a pull request](#create-a-pull-request)
* [Review the code changes](#review-the-code-changes)
* [Merge the feature branch into `main`](#merge-the-feature-branch-into-main)
* [Remove the feature branch](#remove-the-feature-branch)
* [Close the issue](#close-the-issue)

## Create an issue

* If an issue has not yet been created, create a [New Issue](https://github.com/MetOffice/CMEW/issues/new), then:
  * on the right hand side of the page, click on the cog symbol to the right of:
    * `Assignees` to add yourself as an assignee
    * `Projects` to add the issue to the [Climate Model Evaluation Workflow (CMEW)](https://github.com/orgs/MetOffice/projects/28/views/1) project board

## Create a new feature branch from `main`

* Checkout and update the `main` branch:
  ```
  cd <path_to>/CMEW
  git checkout main
  git pull
  ```

* Create and checkout a new feature branch from the `main` branch, where `<feature_branch_name>` is `<issue_number>_<short_description_of_feature>`, e.g. `5_develop_configure_task`: 
  ```
  git checkout -b <feature_branch_name>
  ```

* Share the feature branch to GitHub:
  ```
  git push --set-upstream origin <feature_branch_name>
  ```

## Make changes

### Activate the development environment

* Activate the environment for the current session, where `<version>` is the version of ESMValTool to use (the following commands only need to be executed once per session):
  ```
  module load scitools/community/esmvaltool/<version>
  export CYLC_VERSION=8
  ```

### Modify the code

* Make changes to address the issue; see the [[Wiki: Developer Guide|Developer-Guide]]

### Write tests and documentation

### Run the tests locally

* See the [[Wiki: Developer Guide: Run the tests locally|Developer-Guide#run-the-tests-locally]]

### Build the documentation locally

* See the [[Wiki: Developer Guide: Build the documentation locally|Developer-Guide#build-the-documentation-locally]]

### Validate the workflow locally

* See the [[Wiki: Developer Guide: Validate the workflow locally|Developer-Guide#validate-the-workflow-locally]]

### Commit the code changes

* Commit all local and staged changes:
  ```
  git commit -am "#<issue_number>: <descriptive_commit_message>"
  ```

* If one or more of the pre-commit git hooks fail, the `git commit` command will fail and local modifications to the code will be made; commit all local and staged changes again:
  ```
  git commit -am "#<issue_number>: <descriptive_commit_message>"
  ```

* Share the changes to GitHub:
  ```
  git push
  ```

## Create a pull request

* Ensure the [workflow run](https://github.com/MetOffice/CMEW/actions) for the feature branch is passing before creating a pull request (PR), which will notify the reviewers that the PR is ready for review

* Create either a PR or, if the changes aren't quite ready for review, a draft PR, see [GitHub: Creating the pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request#creating-the-pull-request); also:
  * in the main section of the page:
    * ensure `main` is selected as the base branch
    * use the same title as the issue
    * add `Closes #<issue_number>.` in the first comment box of the PR to automatically link the PR to the issue, see [GitHub: Linking a pull request to an issue](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)
    * if the PR is dependent on other PRs, add details in the description after the above comment
  * on the right hand side of the page, click on the cog symbol to the right of:
    * `Reviewers` to add one or more reviewers (Note: ignore this step if creating a draft PR)
    * `Assignees` to add yourself as an assignee
    * `Projects` to add the PR to the [Climate Model Evaluation Workflow (CMEW)](https://github.com/orgs/MetOffice/projects/28/views/1) project board

* If a draft PR was created, once the changes are ready for review, add a reviewer and then mark the PR as ready for review, see [GitHub: Marking a pull request as ready for review](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review); only at this point will the reviewers be notified

## Review the code changes

* See the [[Wiki: Review Process|Review-Process]]

* Optionally test the code locally as a reviewer:
  * For first time reviewers, clone the repository by following the first three points in [[Wiki: First time developer instructions|First-time-developer-instructions#first-time-developer-instructions]]
  * Checkout and update the `main` branch by following the first point in [Wiki: Create a new feature branch from `main`](#create-a-new-feature-branch-from-main)
  * Checkout the feature branch to be reviewed: `git checkout <feature_branch_name>`
  * Follow [[Wiki: Developer Guide: Run the tests locally|Developer-Guide#run-the-tests-locally]]

## Merge the feature branch into `main`

* Once a `Reviewer` has approved the PR, merge the PR, see [GitHub: Merging a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request):
  * ensure `Squash and merge` is selected by using the down arrow to the right of the green button
  * click the green `Squash and merge` button
  * move the PR number from the end of the message to the start of the message, e.g. `#<PR_number>: <issue_title>`
  * click the green `Confirm squash and merge` button

* If the PR is unable to be merged due to merge conflicts, resolve the conflicts, either via the web editor or the command line, see [GitHub: Resolving a merge conflict on GitHub](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github):
  ```
  git checkout main
  git pull
  git checkout <feature_branch_name>
  git merge main
  <resolve merge conflicts>
  git commit -am "#<issue_number>: Merge latest changes from main"
  git push
  ```

## Remove the feature branch

* Once the PR has been merged, click the `Delete branch` button, see [GitHub: Deleting a branch used for a pull request](https://docs.github.com/en/github/administering-a-repository/deleting-and-restoring-branches-in-a-pull-request#deleting-a-branch-used-for-a-pull-request)

* Remove the local branch:
  ```
  git branch -d <feature_branch_name>
  ```

* Remove stale references associated with `origin`
  ```
  git remote prune origin
  ```

## Close the issue

* If the PR was correctly linked to the issue as described in the [GitHub: Create a pull request](#create-a-pull-request) section, the issue will already be closed