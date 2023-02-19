## Introduction

The Climate Model Evaluation Workflow (CMEW) Development Workflow is based on the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)​.

**First time developers** should follow the [[Wiki: First time developer instructions|First-time-developer-instructions]] before starting any development.

## Summary of branches
* The `main` branch: this branch will be stable and will never contain broken code
* Feature branches: each new feature resides in its own branch; feature branches use `main` as their parent branch

## Basic Workflow
* Create an issue
* Create a new feature branch from `main`
* Make changes:
  * Activate the development environment
  * Modify the code
  * Write tests and documentation
  * Run the tests locally
  * Build the documentation locally
  * Validate the workflow locally
  * Commit the code changes
* Create a pull request
* Review the code changes
* Merge the feature branch into `main`
* Remove the feature branch
* Close the issue

## Requirements
1. <ins>**Feature branch name format**</ins>: Use the format `<issue_number>_<short_description_of_feature>` when naming new feature branches, e.g. `5_develop_configure_task`
1. <ins>**Code guidelines**</ins>: Follow the [[Wiki: Developer Guide|Developer-Guide]] when [[making changes|Detailed-Development-Workflow#make-changes]]
1. <ins>**Commit message format**</ins>: Use the format `#<issue_number>: <descriptive_commit_message>` when writing commit messages
1. <ins>**Pull request creation**</ins>: Use the same title as the issue, add `Closes #<issue_number>.` to the comment box, ensure `Reviewers`, `Assignees`, `Projects` and `Milestone` are defined
1. <ins>**Review process**</ins>: Follow the [[Wiki: Review Process|Review-Process]] when reviewing the code changes
1. <ins>**Merge method**</ins>: Use `Squash and merge` when merging feature branches into `main`
1. <ins>**Pull request commit message format**</ins>: Use the format `#<PR_number>: <issue_title>` when writing the commit message for the pull request

## Detailed Development Workflow
* For those unfamiliar with Git / GitHub, a [[Wiki: Detailed Development Workflow|Detailed-Development-Workflow]] with example commands is available