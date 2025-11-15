## Introduction

The working practices for the Climate Model Evaluation Workflow (CMEW) are based on the [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)​.

**First time developers** must follow the [[Wiki: First time developer instructions|First-time-developer-instructions]] before starting any development.

## Summary of branches

The default branch in this repository is called `main`. The `main` branch is stable and will never contain broken code.

All new developments occur in feature branches. Feature branches typically use the `main` branch as their parent branch.

## Overview

The steps in the working practices that a developer must follow are:

* Create an issue
* Create (and checkout) a new feature branch from `main`
* Activate the development environment
* Make changes:
  * Modify the code
  * Write tests and documentation
  * Validate the workflow locally
  * Run the tests locally
  * Build the documentation locally
  * Commit the code changes
  * Push the changes to GitHub
* Create a pull request
* Request a review
* Merge the feature branch into `main`

The following steps are automated:

* Mark the pull request as "Done":
  * The pull request is automatically moved from the "Approved" column to the "Done" column when the pull request is merged.
  * Remove the feature branch.
  * Close the issue:
    * Pull requests include Closes #<issue_number>. in the first comment box of the pull request. This links the pull request to the issue, which enables the issue to be closed automatically when the pull request is merged. [GitHub: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) provides more information.
    * The issue is automatically moved from the "In progress" column to the "Done" column when the issue is closed.

## Requirements

The steps in the working practices can be accomplished using the method you are most comfortable with. However, the following requirements must be adhered to when contributing to CMEW:

1. <ins>**Feature branch name format**</ins>: Use the format `<issue_number>_<short_description_of_feature>` when naming new feature branches, to make it easier to determine how issues and branches are connected, for example, `5_develop_configure_task`.
1. <ins>**Making changes**</ins>: Follow the [[Wiki: Developer Guide|Developer-Guide]] when [[making changes|Detailed-Working-Practices#make-changes]].
1. <ins>**Commit message format**</ins>: Use the format `#<issue_number>: <descriptive_commit_message>` when writing commit messages, and follow the [Commit message style guide for Git](https://commit.style/).
1. <ins>**Pull request creation**</ins>: Follow the [PR checklist](https://github.com/MetOffice/CMEW/blob/main/.github/pull_request_template.md)
1. <ins>**Review process**</ins>: Follow the [[Wiki: Review Process|Review-Process]] when reviewing the changes
1. <ins>**Merge method**</ins>: Use `Squash and merge` when merging feature branches into `main`
1. <ins>**Pull request commit message format**</ins>: Use the format `#<PR_number>: <issue_title>` when writing the commit message for the pull request, so the pull request number is immediately visible on GitHub, regardless of the length of the pull request title.

## Detailed Working Practices
* For those unfamiliar with Git / GitHub, a [[Wiki: Detailed Working Practices|Detailed-Working-Practices]] with example commands is available.