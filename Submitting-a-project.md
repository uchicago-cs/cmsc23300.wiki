Project submission and grading will be done using a tool called `chisubmit`. This is a command-line tool that is installed on the CS Linux machines.

## Setting up chisubmit

Before you can use chisubmit, you need to set it up with the CMSC 23300 project information. You can do simply by running the following:

    chisubmit course-install --make-default http://www.classes.cs.uchicago.edu/archive/2014/winter/23300-1/cmsc23300-2014.yaml

This will download a file with information about the CMSC 23300 projects, its deadlines, etc. and will set up a course called "cmsc23300-2014" in chisubmit. You will not need to specify this course identifier, since the above command also makes the course the default for any future invocations of chisubmit.

You also need to tell chisubmit what group you are, and what the name of your GitHub repository is. Just run the following (and replace `myteam` with the name of your team):

    CHISUBMIT_TEAM="myteam"
    chisubmit team-create $CHISUBMIT_TEAM
    chisubmit team-gh-repo-set $CHISUBMIT_TEAM cmsc23300-2014-$CHISUBMIT_TEAM

Finally, you need to give chisubmit access to your GitHub account. To do this, you need to generate a [personal API token](https://github.com/blog/1509-personal-api-tokens). Although you can do this through the GitHub website, you can also use a chisubmit command:

    chisubmit gh-token-create

This command will ask you for your GitHub username and password, and will generate the token (you will also see this token show up on your GitHub account settings, under [Applications](https://github.com/settings/applications))

You should now be able to verify that your repository is correctly set up like this:

    chisubmit team-gh-repo-check team1

## Submitting your project with chisubmit

