## Prerequisites

To contribute to CMEW, you must:

* Have a GitHub account.
  * If you don't have a GitHub account, sign up at [GitHub: Sign up to GitHub](https://github.com/signup).
* Have write permissions to the CMEW repository.
  - If there is no pencil icon next to the rendered `README` file in the CMEW repository, you do not have write permissions. Contact Emma Hogan ([@ehogan](https://github.com/ehogan)) to ask for write permissions.

## First time developer instructions

* Set your [username in git](https://docs.github.com/en/get-started/getting-started-with-git/setting-your-username-in-git?platform=linux), [commit e-mail address in git](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=linux#setting-your-commit-email-address-in-git), and [commit e-mail address in GitHub](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=linux#setting-your-commit-email-address-on-github) (your commit e-mail address may already be set; pay particular attention to step 6)
* [Add a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux)
* Clone the repository into the desired repository location:
  ```
  cd <desired_repository_location> 
  git clone git@github.com:MetOffice/CMEW.git 
  cd CMEW
  ```
* Activate the ESMValTool community environment, where `<version>` is the version of ESMValTool to use:
  ```
  module load scitools/community/esmvaltool/<version>
  ```
* Install the [pre-commit](https://pre-commit.com/) git hook scripts:
  ```
  pre-commit install
  ```
  [pre-commit: Install the git hook scripts](https://pre-commit.com/index.html#3-install-the-git-hook-scripts) provides more information. The pre-commit git hooks enables certain checks to automatically run every time a `git commit` command is performed. 

> [!NOTE]
> The pre-commit configuration file
> ([GitHub: CMEW/.pre-commit-config.yaml](https://github.com/MetOffice/CMEW/blob/main/.pre-commit-config.yaml))
> describes what hooks are installed.