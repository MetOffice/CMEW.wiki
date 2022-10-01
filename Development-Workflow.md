The Climate Assessment Workflow (CAW) Development Workflow is based on the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)​. 

## Summary of branches
* The `main` branch: this branch contains stable code (it must never contain broken code)
* Feature branches: each new feature resides in its own branch; feature branches use `main` as their parent branch

## First time developers
* Set your:
  * [username in git](https://docs.github.com/en/github/getting-started-with-github/getting-started-with-git/setting-your-username-in-git#setting-your-git-username-for-every-repository-on-your-computer) (ignore step 1 / the comment about Git Bash)
  * [commit e-mail address in git](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/managing-email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-in-git) (ignore step 1 / the comment about Git Bash)
  * [commit e-mail address on GitHub](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/managing-email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-on-github) (your commit e-mail address may already be set; pay particular attention to step 6)
* [Add a new SSH key to your GitHub account](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)
* Clone the repository:
  ```
  cd <path_to_where_you_want_to_clone_to> 
  git clone git@github.com:MetOffice/climate-assessment-workflow.git
  cd climate-assessment-workflow
  ```
* Install the pre-commit git hooks defined in the `.pre-commit-config.yaml` file, where `<version>` is the version of ESMValTool to use:
  ```
  module load scitools/community/esmvaltool/<version>
  pre-commit install
  ```
  (The pre-commit git hooks enables certain checks to automatically run every time a `git commit` command is performed)

## Basic Workflow
* [Create an issue](#create-an-issue)
* [Create a new feature branch](#create-a-new-feature-branch)
* [Modify the code](#modify-the-code)
  * [Validate the code locally](#validate-the-code-locally)
  * [Run the tests locally](#run-the-tests-locally)
  * [Build the documentation locally](#build-the-documentation-locally)
  * [Commit the code changes](#commit-the-code-changes)
* [Create a pull request](#create-a-pull-request)
* [Review the code changes](#review-the-code-changes)
* [Merge the pull request](#merge-the-pull-request)
* [Remove the feature branch](#remove-the-feature-branch)
* [Close the issue](#close-the-issue)

## Create an issue
* If an issue has not yet been created, create one [here](https://github.com/MetOffice/climate-assessment-workflow/issues/new), then:
  * on the right hand side of the page, click on the cog symbol to the right of:
    * `Assignees` to add yourself as an assignee
    * `Projects` to add the issue to the [Climate Assessment Workflow (CAW)](https://github.com/orgs/MetOffice/projects/28/views/1) project board

## Create a new feature branch
* Activate the environment for the current session, where `<version>` is the version of ESMValTool to use (the following commands only need to be executed once per session):
  ```
  module load scitools/community/esmvaltool/<version>
  export CYLC_VERSION=8
  ```
* Checkout and update the `main` branch:
  ```
  cd <path_to>/climate-assessment-workflow
  git checkout main
  git pull
  ```
* Create and checkout a new feature branch from the `main` branch, where `<feature_branch_name>` is `<issue_number>_<short_description_of_feature>`, e.g. `1_add_skeleton_structure`: 
  ```
  git checkout -b <feature_branch_name>
  ```
* Share the feature branch to GitHub:
  ```
  git push --set-upstream origin <feature_branch_name>
  ```

## Modify the code
* Make changes to address the issue; see the [Wiki: Developer Guide](Developer-Guide)

### Validate the code locally
* Change to the workflow directory:
  ```
  cd <path_to>/climate-assessment-workflow/climate-assessment-workflow
  ```
* [Validate the Cylc workflow](https://cylc.github.io/cylc-doc/stable/html/user-guide/writing-workflows/configuration.html#validation):
  ```
  cylc validate .
  ```
  Note: `cylc validate` only works after pre-processing Jinja2 branches.
* Run the [Cylc configuration linter](https://cylc.github.io/cylc-doc/stable/html/user-guide/writing-workflows/configuration.html#module-cylc.flow.scripts.lint) to help spot issues in unprocessed files:
  ```
  cylc lint
  ```
* [Validate the format of Rose configuration files](https://metomi.github.io/rose/doc/html/api/command-reference.html#rose-config-dump), and commit any changes:
  ```
  rose config-dump
  ```
* [Validate the Rose configuration metadata](https://metomi.github.io/rose/doc/html/api/command-reference.html#command-rose-metadata-check):
  ```
  rose metadata-check -C meta/
  ```

### Run the tests locally
* Run the tests; these tests ensure that the expected output files are generated by the CAW (the Recipe Test Workflow ensures the contents of the output files are as expected):
  ```
  cylc install -O metoffice -O test
  cylc play climate-assessment-workflow
  ```
* Ensure the tests pass, see, e.g. http://fcm1/cylc-review/.

### Build the documentation locally
* Build the documentation:
  ```
  cd <path_to>/climate-assessment-workflow/doc
  make html
  ```
* View the documentation:
  ```
  gio open build/html/index.html
  ```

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
* Create either a PR or, if the changes aren't quite ready for review, a draft PR, see [GitHub: Creating the pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request#creating-the-pull-request); also:
  * in the main section of the page:
    * ensure `main` is selected as the base branch
    * use the same title as the issue
    * add `Closes #<issue_number>.` in the description of the PR to automatically link the PR to the issue, see [GitHub: Linking a pull request to an issue](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)
    * if the PR is dependent on other PRs, add details in the description after the above comment
  * on the right hand side of the page, click on the cog symbol to the right of:
    * `Reviewers` to add one or more reviewers (Note: ignore this step if creating a draft PR)
    * `Assignees` to add yourself as an assignee
    * `Projects` to add the PR to the [Climate Assessment Workflow (CAW)](https://github.com/orgs/MetOffice/projects/28/views/1) project board
* If a draft PR was created, once the changes are ready for review, add a reviewer and then mark the PR as ready for review, see [GitHub: Marking a pull request as ready for review](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review); only at this point will the reviewers be notified

## Review the code changes
* Once the reviewer receives notification via e-mail that a pull request (PR) is ready for review, the reviewer should perform and submit a review, see [GitHub: Reviewing proposed changes in a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/reviewing-proposed-changes-in-a-pull-request)
* The reviewer should:
  * for first time reviewers, clone the repository by following the first three points in [First time developers](#first-time-developers)
  * activate the environment, then checkout and update the main branch by following the first two points in [Create a new feature branch](#create-a-new-feature-branch)
  * checkout the feature branch to be reviewed: `git checkout <feature_branch_name>`
  * follow the [Wiki: Review Process](Review-Process)

## Merge the pull request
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