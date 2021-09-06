# Git Workflow For Outside Contributions

> Thank you for wanting to help, please follow these guidelines.  We only accept pull requests for current issues, as you will see in the documentation below you will need the issue# during your pull request.  Our slack channel is open to all, [Please join our slack channel](https://join.slack.com/t/code-experiment/shared_invite/zt-founos13-TUgJVFsUW04zQEsDh2fIlA).

If you don't have git on your machine, [install it]( https://help.github.com/articles/set-up-git/).

## First Steps

Please make note of the current issue# you want to work on, you will need this later.

Leave a comment with a brief summary of what you plan to do to fix the issue.


## Fork this repository

Fork this repository by clicking on the fork button on the top of this page.
This will create a copy of this repository in your account.


## Clone the repository

Now clone the forked repository to your machine. Go to your GitHub account, open the forked repository, click on the clone button and then click the *copy to clipboard* icon.

Open a terminal and run the following git command:

```
git clone "url you just copied"
```
where "url you just copied" (without the quotation marks) is the url to this repository (your fork of this project). See the previous steps to obtain the url.

> For example:
```
git clone https://github.com/this-is-you/code-experiment-website.git
```
Where `this-is-you` is your GitHub username. Here you're copying the contents of the code-experiment-website repository on GitHub to your computer.


## Create a branch

Change to the repository directory on your computer (if you are not already there):

```
cd code-experiment-website
```
Now create a branch using the `git checkout` command:
> Please make sure the branch-name is the issue#number
```
git checkout -b <add-your-new-branch-name>
```

> For example:
```
git checkout -b issue#10
```


## Make necessary changes and commit those changes

Now open the code into your favorite editor and start making any changes you feel are needed to fix the issue.

You will want to add and commit your changes when finished.
> Please make sure to add one of the following words along with the issue# in your commit msg.  `fix, fixes, fixed, resolve, resolves, resolved`.
```
git add .
git commit -m "<Your Commit Message> <keyword> <issue#>"
```
replacing `<Your Commit Message>` with your actual commit message.

replacing `<keyword>` with one of the following keywords `fix, fixes, fixed, resolve, resolves, resolved`.

replacing `<issue#>` with your issue number `#112, #29, #10, etc`.

> Example: git commit -m "I modified the variable and it fixes issue #112"

This should link your pull request to the issue.  [learn more](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)

## Push changes to GitHub

Push your changes using the command `git push`:
```
git push origin <add-your-branch-name>
```
replacing `<add-your-branch-name>` with the name of the branch you created earlier.


## Submit your changes for review

If you go to your repository on GitHub, you'll see a  `Compare & pull request` button. Click on that button.

Change the title and description of this pull request to have your [issue#number] along with one of the keywords from before.

> Example: [issue#112] I modified the variable and it fixes #112

Don't forget to have this in the title and description, along with any other comments.  Be mindful when you use the `#` you should get a popup that lists the various issue numbers, if you didn't get the popup you might be typing something wrong.  We need the `fixes #112` in order to close the issue automatically after the pull request is merged.

This should link your pull request to the issue.  [learn more](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)

Now submit the pull request.

A team member will review your changes, please keep an eye out for any requested changes during this review.  Once all the code is working and they like the changes, they will merge it into the repo.  Thank you for the help!

[Back To Top](#Git-Workflow-For-Outside-Contributions)