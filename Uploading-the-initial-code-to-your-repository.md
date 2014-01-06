For each project, we provide some initial code that you must upload to your repository. We need you to upload this code in a very specific way, to make sure that our grading scripts can find your code, build it, and run tests on it.

In this page we provide the exact commands you need to run to set up your repository. Some of them will look like dark magic but, at this point, you do not need to understand them. We provide a more detailed explanation below in case you're interested.

## Preliminaries

* If you are new to Git, make sure you've read the [Using Git and GitHub](Using-Git-and-GitHub) page.
* Make sure you have added your SSH public key to your GitHub account (otherwise, you will only have read-only access to GitHub). You can do this in this page: https://github.com/settings/ssh. If you do not know what an SSH key is, or do not know how to generate one, read https://help.github.com/articles/generating-ssh-keys.
* Once your repository is created, you will get an e-mail telling you what your repository name is (it will be something in the form of "cmsc23300-2014-foobar"). Make a note of this name, as you'll need it to set up your repository.
* Only one of the team members needs to initialize the repository. In other words, do _not_ follow these instructions more than once. Once one of you has initialized the repository, the other team member will be able to simply create a local copy of the (initialized) GitHub repository that you are both sharing.
* The first thing you need to do is create an empty local repository. In an empty directory, run the following:

        git init

## Project 1

To initialize your repository for project 1, run the following commands from inside your local repository (i.e., the directory where you ran `git init`). Make sure you substitute `cmsc23300-2014-foobar` with your repository name.

    REPO_NAME=cmsc23300-2014-foobar
    git remote add -f origin git@github.com:uchicago-cs/$REPO_NAME.git
    git remote add -f chirc_upstream git@github.com:uchicago-cs/chirc.git
    git branch chirc_branch chirc_upstream/master
    git read-tree --prefix=chirc/ -u chirc_branch
    git commit -m "Importing chirc"

At this point, you have only committed the code to your local repository. To push it to your GitHub repository, run the following:

    git push -u origin master

If you want to create other copies of the repository (e.g., if you are the team member who did _not_ run the above commands) just run the following _after_ the repository has been initialized:

    git clone git@github.com:uchicago-cs/$REPO_NAME.git

If we make any changes to the upstream repository, and you want to merge them into your repository, you need to run the following commands. Note that this will only work from the directory where you ran the original initialization commands:

    git checkout chirc_branch
    git pull
    git checkout master
    git merge --squash -s subtree --no-commit chirc_branch

Note that the last command will print this:

    Squash commit -- not updating HEAD
    Automatic merge went well; stopped before committing as requested

This is the expected output. Finally, commit your changes:

    git commit -m "Merging from upstream chirc"

## Project 2

Coming soon.

## Project 3

Coming soon. 

## What's going on