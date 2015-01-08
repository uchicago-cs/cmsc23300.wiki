We use a command-line tool called `chisubmit` to manage teams and their repositories in this course. This tool is installed on all the CS machines, and you need to run the following commands to get access to the CMSC 23300 course on it:

    chisubmit-get-credentials --url https://chisubmit.cs.uchicago.edu/api/v0/
    chisubmit student course set-default cs233-win-15

When prompted for your "chisubmit username" and "chisubmit password", just use your CNetID and password.

Before you can register your team (and get your GitHub repository), you need to tell chisubmit what your GitHub username is. To do this, just run:

    chisubmit student course set-git-username GITHUB_USERNAME

Where `GITHUB_USERNAME` should be replaced by your GitHub username.

Now, let's say that you are `studentA` and your project partner is `studentB`. To register as a team, you (`studentA`) must run this command:

    chisubmit student assignment register p1a --partner studentB

And your partner (`studentB`) must run this command:

    chisubmit student assignment register p1a --partner studentA

You will be assigned a team name which will be composed of your CNetIDs (e.g., in this case, the team name would be `studentA-studentB`. You can see the list of teams you are in with this command:

    chisubmit student team list

And you can use this command to check the status of your team (and, in particular, whether your partner has completed their part of the registration):

    chisubmit student team show TEAMNAME

(where `TEAMNAME` should be replaced by your team name)

Once you have both registered for the first project (`p1a`), a GitHub repository will be created for you. Please note that there is usually a lag of 10 minutes between completing your registration and having your repository created. You will receive an "invitation e-mail" from GitHub asking you to join a group. Make sure you accept this invitation; you will not be able to access your repository until you do. If you do not receive such an e-mail, you should still be able to accept the invitation by going to https://github.com/uchicago-cs.

Once your repository has been created, _do not initialize or upload anything to your repository_. You should follow the instructions described in [Uploading the initial code to your repository](Uploading-the-initial-code-to-your-repository). 