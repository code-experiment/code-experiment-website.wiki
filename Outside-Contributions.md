# Outside Contributions

> Thank you for wanting to help make this site better!  Please follow these guidelines.

If you don't have git on your machine, [install it]( https://help.github.com/articles/set-up-git/).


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
```
git checkout -b <add-your-new-branch-name>
```

> For example:
```
git checkout -b issue#10
OR
git checkout -b navbar-styles
```


## Make necessary changes and commit those changes

Now open the code into your favorite editor and start making any changes you feel are needed.

You will want to add and commit your changes when finished.
```
git add .
git commit -m "<Your Commit Message>"
```
replacing `<your-name>` with your actual commit message.


## Push changes to GitHub

Push your changes using the command `git push`:
```
git push origin <add-your-branch-name>
```
replacing `<add-your-branch-name>` with the name of the branch you created earlier.


## Submit your changes for review

If you go to your repository on GitHub, you'll see a  `Compare & pull request` button. Click on that button.

Now submit the pull request.

A team member will review your changes, please keep an eye out for any requested changes during this review.  Once all the code is working and they like the changes, they will merge it into the repo.  Thank you for the help!

[Back To Top](#Outside-Contributions)