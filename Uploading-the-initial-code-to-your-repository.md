For each project, we provide some initial code that you must upload to your repository. We need you to upload this code in a very specific way, to make sure that our grading scripts can find your code, build it, and run tests on it.

In this page we provide the exact commands you need to run to set up your repository. Some of them will look like dark magic but, at this point, you do not need to understand them. We provide a more detailed explanation below in case you're interested.

## Preliminaries

* If you are new to Git, make sure you've read the [Using Git and GitHub](Using-Git-and-GitHub) page.
* Once your repository is created, you will get an e-mail telling you what your repository name is (it will be something in the form of "cmsc23300-2014-foobar"). Make a note of this name, as you'll need it to set up your repository.
* Only one of the team members needs to initialize the repository. In other words, do _not_ follow these instructions more than once. Once one of you has initialized the repository, the other team member will be able to simply create a local copy of the (initialized) GitHub repository that you are both sharin.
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

## Project 2

Coming soon.

## Project 3

Coming soon. 

## What's going on