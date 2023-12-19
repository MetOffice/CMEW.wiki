## Introduction
To get access to this page, first time developers must:
* sign up for a [GitHub account](https://github.com/join) if they don't already have one
  * they should use their Met Office email address, ideally prefixing their GitHub user name with `mo-`
* request access to the MO organisation in GitHub via [ServiceNow](https://metoffice.service-now.com/sp?id=sc_cat_item&sys_id=e77e20a2db636740d4d79414db9619e9) if they don't already have access and wait for approval (approval typically occurs within 24 hours)
* request to be added to this repository (Emma Hogan has the role of `Admin` and can add first time developers to this repository)

## First time developer instructions
* Set your [username in git](https://docs.github.com/en/get-started/getting-started-with-git/setting-your-username-in-git?platform=linux), [commit e-mail address in git](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=linux#setting-your-commit-email-address-in-git), and [commit e-mail address in GitHub](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=linux#setting-your-commit-email-address-on-github) (your commit e-mail address may already be set; pay particular attention to step 6)
* [Add a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux)
* Clone the repository:
  ```
  cd <path_to_where_you_want_to_clone_to> 
  git clone git@github.com:MetOffice/CMEW.git 
  cd CMEW
  ```
* Install the [pre-commit](https://pre-commit.com/) git hooks defined in the `.pre-commit-config.yaml` file, where `<version>` is the version of ESMValTool to use:
  ```
  module load scitools/community/esmvaltool/<version>
  pre-commit install
  ```
  (The pre-commit git hooks enables certain checks to automatically run every time a `git commit` command is performed)