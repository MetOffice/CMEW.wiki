1. The reviewer should refer to the [Review checklist](#review-checklist) when reviewing
1. Once the developer receives notification that a review has been submitted, the developer should respond to each review comment:
   * if changes are made in response to a review comment, reply to the comment with a link to the commit containing the change
     * Changes can be committed to the branch and pushed at any time after the PR has been created; the PR will update automatically
     * The shortened SHA renders as a link automatically in comments, see [GitHub: Commit SHAs](https://docs.github.com/en/github/writing-on-github/autolinked-references-and-urls#commit-shas)
   * if no changes are made, reply to the comment to explain the reasons behind the decision not to make a change
   * the developer should not click the `Resolve conversation` button; only the reviewer should click this button when they approve the changes related to that review comment
1. Once the developer has responded to each review comment, the developer should re-request a review, see [GitHub: Re-requesting a review](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/incorporating-feedback-in-your-pull-request#re-requesting-a-review)
1. The reviewer should either:
   * approve the change related to the review comment by clicking the `Resolve conversation` button, see [GitHub: Resolving conversations](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/commenting-on-a-pull-request#resolving-conversations)
   * submit additional review comments
1. If the developer and the reviewer agree that responding to a review comment would create an excessively large or unrelated change (taking into consideration that smaller changes may not be worked on if the change is postponed), open a new [software task](https://github.com/MetOffice/MO-ESMValTool-Dev-Tutorial/issues/new) to make the change
1. The above steps should be repeated until the reviewer has approved all changes
1. Once the reviewer has approved all changes, the reviewer should approve the PR, see [GitHub: Approving a pull request with required reviews](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/approving-a-pull-request-with-required-reviews)
1. Once the developer receives notification that the PR has been approved, the developer should [[Merge the pull request|Development-Workflow#merge-the-pull-request]]

## Review checklist
* General:
  * Do the changes:
    * address the issue linked to from the PR?
    * require changes to the user guide?
    * require an entry to be added to `.gitignore`?
  * Have all checks on the PR passed? 
* Code:
  * Does the code follow the recommendations in the [[Developer Guide|Developer-Guide]]?
  * Does the code validate locally? (follow [[Validate the code locally|Development-Workflow#validate-the-code-locally]])
* Documentation:
  * Does the documentation build locally? (follow [[Build the documentation locally|Development-Workflow#build-the-documentation-locally]])
  * Do the HTML pages render correctly? Do all links work?
  * Does the documentation correctly describe the code?
  * Do the steps in the "Quick Start" section work?