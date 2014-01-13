Project submission and grading will be done using a tool called `chisubmit`. This is a command-line tool that is installed on the CS Linux machines.

## Setting up chisubmit

Before you can use chisubmit, you need to set it up with the CMSC 23300 project information. You can do simply by running the following:

    chisubmit course-install --make-default http://www.classes.cs.uchicago.edu/archive/2014/winter/23300-1/cmsc23300-2014.yaml

This will download a file with information about the CMSC 23300 projects, its deadlines, etc. and will set up a course called "cmsc23300-2014" in chisubmit. You will not need to specify this course identifier, since the above command also makes the course the default for any future invocations of chisubmit.

You also need to tell chisubmit what team you are, and what the name of your GitHub repository is. Just run the following (and replace `myteam` with the name of your team):

    CHISUBMIT_TEAM="myteam"
    chisubmit team-create $CHISUBMIT_TEAM
    chisubmit team-gh-repo-set $CHISUBMIT_TEAM cmsc23300-2014-$CHISUBMIT_TEAM

Finally, you need to give chisubmit access to your GitHub account. To do this, you need to generate a [personal API token](https://github.com/blog/1509-personal-api-tokens). Although you can do this through the GitHub website, you can also use a chisubmit command:

    chisubmit gh-token-create

This command will ask you for your GitHub username and password, and will generate the token (you will also see this token show up on your GitHub account settings, under [Applications](https://github.com/settings/applications))

You should now be able to verify that your repository is correctly set up like this:

    chisubmit team-gh-repo-check $CHISUBMIT_TEAM

## Submitting your project with chisubmit

To submit a project for grading, you first need to select the specific commit you want us to grade. Commits in git are identified by a SHA-1 hash, and look something like this:

    4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5

You can see the list of commits in your repository by running the following:

    git log

Or, if you simply want to get the SHA-1 hash of the latest commit in your `master` branch, you can just run this:

    git rev-parse master

Once you've identified the commit you want to submit (we will refer to it as `$COMMIT_SHA`), you just need to run the following:

    chisubmit team-project-submit <team-id> <project-id> <commit-sha> <num-extensions>

Where:

* `<team-id>` is your team identifier (i.e., the "team name" you signed up with). This is not to be confused with your GitHub repository name, which is `cmsc23300-2014-` followed by your team identifier.
* `<project-id>` is the project identifier. Your instructor will tell you what identifier to use, but you can also see the list of possible project ids by running `chisubmit project-list`.
* `<commit-sha>` is the SHA-1 hash of the commit you want to submit.
* `<num-extensions>` is the number of extensions you are using on this submission.

For example, the command could look something like this:

    chisubmit team-project-submit team-peeta p1a 4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5 1

You will be given an opportunity to verify the details of the submission before you actually submit your code. For example, the above command would print something like this:

    You are going to tag your code for Project 1a as ready to grade.
    The commit you are submitting is the following:
    
          Commit: 4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5
            Date: 2014-01-05T00:26:47
         Message: Project 1a done
          Author: Borja Sotomayor <borja@cs.uchicago.edu>

    The number of extensions you are requesting (1) is acceptable.
    Please note that this program does not check how many extensions
    you have left. It only checks whether the number of extensions is
    correct given the deadline for the project.
    
    Are you sure you want to continue? (y/n):

As noted in this message, `chisubmit` will validate that the number of extensions you're requesting is acceptable based on the submission time and the deadline, but doesn't keep track of how many extensions you've used in total. If the number of extensions you requested is incorrect, or if there are any other problems with your submission, `chisubmit` will alert you about this before you proceed, and will give you a chance to cancel the submission.

When making a submission, please take the following into account:

* You do `not` need to ask permission to use an extension, and you do `not` need to notify the instructor via e-mail that you are taking an extension. Just specifying it when you run `chisubmit team-project-submit` is enough. If you use more than the number of extensions allowed throughout the quarter, we will notify you.
* If you make a submission, and realize you want to change something in your submission, all you have to do is make the changes, commit them, and run `chisubmit team-project-submit` again to specify the new commit (assuming that the new commit is still before the deadline).

## Other useful chisubmit commands

### project-deadline-show

You can use the `project-deadline-show` command to check a project's deadline. This command will also tell you how much time is left until the deadline or, if the deadline has passed, how many extensions you would need to request. For example:

    $ chisubmit project-deadline-show p1a
    Project 1a
    
          Now: 2014-01-05 16:34:10-06:00
     Deadline: 2014-01-14 20:00:00-06:00
    
    The deadline has not yet passed
    You have 9 days, 3 hours, 36 minutes, 53 seconds left
