For each project, we provide some initial code that you must upload to your repository. We need you to upload this code in a very specific way, to make sure that our grading scripts can find your code, build it, and run tests on it.

In this page we provide the exact commands you need to run to set up your repository. Some of them will look like dark magic but, at this point, you do not need to understand them. We provide a more detailed explanation below in case you're interested.

## Preliminaries

* If you are new to Git, make sure you've read the [Using Git and GitHub](Using-Git-and-GitHub) page.
* Make sure you have added your SSH public key to your GitHub account (otherwise, you will only have read-only access to GitHub). You can do this in this page: https://github.com/settings/ssh. If you do not know what an SSH key is, or do not know how to generate one, read https://help.github.com/articles/generating-ssh-keys.
* Once your repository is created, you will get an e-mail telling you what your repository name is (it will be something in the form of "cmsc23300-2014-foobar"). Make a note of this name, as you'll need it to set up your repository.
* Only one of the team members needs to initialize the repository. In other words, do _not_ follow these instructions more than once. Once one of you has initialized the repository, the other team member will be able to simply create a local copy of the (initialized) GitHub repository that you are both sharing.
* The first thing you need to do is create an empty local repository. In an empty directory, run the following:

        git init

    For the procedure described in this page to work, you also need to make sure that there is at least one commit in your repository. You can simply add a README file with the names of the students in your group, and commit it like so:

        git add README
        git commit -m "Added README"

* The procedure described in this page relies on a the `git subtree` subcommand. This command was added in Git 1.7.11 and, unfortunately, many operating systems (most notably some recent versions of Ubuntu) have earlier versions of Git (or versions of Git where subtree is included but disabled by default).

    If this subcommand is not available on your version of Git, try installing a newer version if possible. Note that it is also possible to enable `subtree` on earlier versions of Git, but it requires [some legwork](http://engineeredweb.com/blog/how-to-install-git-subtree/). You can also download the Git source code and manually install only the subtree subcommand (https://github.com/git/git/blob/master/contrib/subtree/INSTALL).

    Please note that `git subtree` _is_ available on the CS machines.

## Project 1

To initialize your repository for project 1, run the following commands from inside your local repository (i.e., the directory where you ran `git init`). Make sure you substitute `cmsc23300-2014-foobar` with your repository name.

    REPO_NAME=cmsc23300-2014-foobar
    git remote add -f origin git@github.com:uchicago-cs/$REPO_NAME.git
    git remote add -f chirc-upstream git@github.com:uchicago-cs/chirc.git
    git subtree add --prefix chirc chirc-upstream master --squash

At this point, you have only added the code to your local repository. To push it to your GitHub repository, run the following:

    git push -u origin master

If you want to create other copies of the repository (e.g., if you are the team member who did _not_ run the above commands) just run the following _after_ the repository has been initialized:

    git clone git@github.com:uchicago-cs/$REPO_NAME.git

If we make any changes to the upstream repository, and you want to merge them into your repository, you need to run the following command:

    git subtree pull --prefix chirc chirc-upstream master --squash

## Project 2

The process is the same as the one described for Project 1, except with the following commands to add the initial code:

    git remote add -f chitcp-upstream git@github.com:uchicago-cs/chitcp.git
    git subtree add --prefix chitcp chitcp-upstream master --squash

And the following command to pull any updates from upstream:

    git subtree pull --prefix chitcp chitcp-upstream master --squash

## Project 3

The process is the same as the one described for Project 1, except with the following commands to add the initial code:

    git remote add -f simple-router-upstream git@github.com:uchicago-cs/simple-router.git
    git subtree add --prefix simple-router simple-router-upstream master --squash

And the following command to pull any updates from upstream:

    git subtree pull --prefix simple-router simple-router-upstream master --squash