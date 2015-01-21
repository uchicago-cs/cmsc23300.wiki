## Preliminaries

* Submissions are made using the `chisubmit` tool.
* Before making a submission, make sure you have pushed your code to GitHub. If your code hasn't been pushed to GitHub, then `chisubmit` will not see it.
* chisubmit needs to be able to access your GitHub repository to verify that your code is there. To do so, you need to fetch a separate set of GitHub credentials (distinct from the chisubmit credentials you obtained when you first started using chisubmit). You can do this just by running this:

        chisubmit student course get-git-credentials

## Selecting the commit you want to submit

To submit a project for grading, you first need to select the specific commit you want us to grade. Commits in git are identified by a SHA-1 hash, and look something like this:

    4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5

You can see the list of commits in your repository by running the following:

    git log

Or, if you simply want to get the SHA-1 hash of the latest commit in your `master` branch, you can just run this:

    git rev-parse master

## Making the submission

Once you've identified the commit you want to submit, you need to run the following **BEFORE THE DEADLINE**:

    chisubmit student assignment submit <team-id> <assignment-id> <commit-sha>

Where:

* `<team-id>` is your team identifier (i.e., the "team name" you signed up with). This is not to be confused with your GitHub repository name, which is `cs233-win-15` followed by your team identifier.
* `<assignment-id>` is the project identifier. Your instructor will tell you what identifier to use, but you can also see the list of possible assignment ids by running `chisubmit student assignment list`.
* `<commit-sha>` is the SHA-1 hash of the commit you want to submit.

For example, the command could look something like this:

    chisubmit student assignment submit amr-borja p1a 4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5

You will be given an opportunity to verify the details of the submission before you actually submit your code. For example, the above command would print something like this:

    You are going to make a submission for p1a (chirc: Part 1).
    The commit you are submitting is the following:
    
          Commit: 4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5
            Date: 2015-01-07 08:55:31
         Message: Ready for submission
          Author: Borja Sotomayor <borja@cs.uchicago.edu>
    
    PLEASE VERIFY THIS IS THE EXACT COMMIT YOU WANT TO SUBMIT
    
    Your team currently has 4 extensions
    
    You are going to use 0 extensions on this submission.
    
    You will have 4 extensions left after this submission.

    Are you sure you want to continue? (y/n):

Again, the above has to be run _before the deadline_. If you fail to do so, it doesn't matter if your code was pushed to GitHub before the deadline. For your code to be accepted for grading, you must also run the `chisubmit` submission command before the deadline. The `chisubmit` system will mercilessly stop accepting submissions once the deadline has passed.

## Using extensions

If you are using one of your extensions in this submission, then you need to run the following:

    chisubmit student assignment submit <team-id> <project-id> <commit-sha> --extensions <num-extensions>

i.e., the same as before, but with an additional `--extensions` parameter to specify how many extensions you are using in this submission. If you are using an extension, you need to run the above command before the "adjusted deadline". So, if the deadline is January 12 at 8pm, and you plan to use two extensions, then you need to run the above command before January 14 at 8pm.

For example, you could run the command like this:

    chisubmit student assignment submit amr-borja p1a 4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5 --extensions 1

`chisubmit` will validate that the number of extensions you're requesting is acceptable based on the submission time, the deadline, and the number of extensions you have left. `chisubmit` will not allow you to submit your code if you try to request too many or not enough extensions (or if you do not have sufficient extensions to make the submission).

Please note that you do _not_ need to ask permission to use an extension, and you do _not_ need to notify the instructor via e-mail that you are taking an extension. Just specifying it when you run `chisubmit` is enough.

## Amending a submission

If you make a submission, and realize you want to change something in your submission, all you have to do is make the changes, commit them, and run `chisubmit student assignment submit` with the new commit and with the `--force` option. For example: 

    chisubmit student assignment submit amr-borja p1a 3bc2ab13a504393e12c48a3b8a56510a901329fd --force

`chisubmit` will warn you that there is an existing submission, and will ask you to confirm that you want to make a new one:

    WARNING: Submission tag 'p1a' already exists and you have requested that it be overwritten
    It currently points to this commit:
    
          Commit: 4eac77c9f11dfb101dbbbe3e9f2df07c40f9b2f5
            Date: 2015-01-07 08:55:31
         Message: Ready for submission
          Author: Borja Sotomayor <borja@cs.uchicago.edu>
    
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    THE ABOVE SUBMISSION FOR p1a (chirc: Part 1) WILL BE CANCELLED.
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    
    If you continue, your submission for p1a (chirc: Part 1)
    will now point to the following commit:
    
          Commit: 3bc2ab13a504393e12c48a3b8a56510a901329fd
            Date: 2015-01-07 08:59:31
         Message: Ok, really ready for submission now
          Author: Borja Sotomayor <borja@cs.uchicago.edu>
    
    PLEASE VERIFY THIS IS THE EXACT COMMIT YOU WANT TO SUBMIT
    
    Your team currently has 4 extensions

    You used 0 extensions in your previous submission of this assignment.
    and you are going to use 0 additional extensions now.
    
    You will have 4 extensions left after this submission.
    
    Are you sure you want to continue? (y/n):  y

Like your first submission, you can only re-submit _before the deadline_. Once the deadline passes, you cannot modify your submission, not even if you use extensions.

If you make a submission and, before the deadline, you realize you want to use an extension (and re-submit after the deadline with an extension), then you need to make sure you **cancel** your submission before the deadline.

    chisubmit student assignment cancel-submit amr-borja p1a

You will see something like this:

    This is your existing submission for assignment pa1:
    
          Commit: 3bc2ab13a504393e12c48a3b8a56510a901329fd
            Date: 2015-01-07 08:59:31
         Message: Ok, really ready for submission now
          Author: Borja Sotomayor <borja@cs.uchicago.edu>
    
    Are you sure you want to cancel this submission? (y/n):  y
    
    Your submission has been cancelled.

## Other useful chisubmit commands

### chisubmit student assignment list

Shows the list of assignments, including their deadlines:

    $ chisubmit student assignment list
    p1a	2015-01-12 20:00:00-06:00	chirc: Part 1
    p1b	2015-01-22 20:00:00-06:00	chirc: Part 2
    p1c	2015-02-02 20:00:00-06:00	chirc: Part 3
    p2a	2015-02-18 20:00:00-06:00	chitcp: Part 1
    p2b	2015-02-25 20:00:00-06:00	chitcp: Part 2
    p3	2015-03-11 20:00:00-05:00	Simple Router

### chisubmit student assignment show-deadline ASSIGNMENT_ID

Provides more details about the deadline of an assignment:

    $ chisubmit student assignment show-deadline p1a
    chirc: Part 1
    
          Now: 2015-01-10 20:19:29-06:00
     Deadline: 2015-01-12 20:00:00-06:00
    
    The deadline has not yet passed
    You have 1 days, 23 hours, 40 minutes, 31 seconds left

If the deadline has passed, it will tell you how many extensions you need:

    $ chisubmit student assignment show-deadline pa0
    Programming Assignment 0 -- TESTING
    
          Now: 2015-01-10 20:21:12-06:00
     Deadline: 2015-01-10 17:00:00-06:00
    
    The deadline passed 0 days, 3 hours, 21 minutes, 12 seconds ago
    If you submit your assignment now, you will need to use 1 extensions

### chisubmit student team show TEAM_ID

Will show you information about the team, including the number of extensions remaining, assignments you are registered for, and extensions used in previous assignments:

    $ chisubmit student team show the-reticent-reallocs
    Team name: the-reticent-reallocs
    
    Extensions available: 3
    
    STUDENTS
    --------
    jmalloc: Mallock, John  (CONFIRMED)
    sprintf: Printeffe, Sarah  (CONFIRMED)

    ASSIGNMENTS
    -----------
    ID: pa1
    Name: Programming Assignment 1
    Deadline: 2015-01-10 20:00:00-06:00
    Last submitted at: 2015-01-10 20:28:39-06:00
    Extensions used: 1
    
    ID: pa2
    Name: Programming Assignment 2
    Deadline: 2015-01-11 20:00:00-06:00
    Last submitted at: 2015-01-10 20:28:40-06:00
    Extensions used: 0
    
    ID: pa3
    Name: Programming Assignment 3
    Deadline: 2015-01-12 20:00:00-06:00
    NOT SUBMITTED
