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
