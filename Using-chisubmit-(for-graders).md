This page includes some basic instructions for graders on how to use `chisubmit`.

### One-time setup

1. Install the development version of chisubmit:

        git clone git@github.com:uchicago-cs/chisubmit.git
        cd chisubmit
        git checkout dev
        sudo pip install -e .

   Note: The CS machines have a fairly recent version of chisubmit and you should be able to run all the commands describe in this page on the CS machines. But, if we need to push changes quickly, it's easier if you're using the "dev" version.

2. Get your chisubmit credentials. When asked for you chisubmit username and password, enter your CNetID and password.

        chisubmit-get-credentials --url https://chisubmit.cs.uchicago.edu/api/v0/

3. Set cs233-win-15 as your default course:

        chisubmit student course set-default cs233-win-15

4. Log into GitHub and add your SSH key to your profile. Fetch a GitHub API token for chisubmit to use:

        chisubmit grader get-git-credentials

   When asked for your "git username" and "git password", enter your GitHub username and password.

5. Log into https://git-dev.cs.uchicago.edu/ and add your SSH key to your profile. Fetch a GitLab API token for chisubmit to use:

        chisubmit grader get-git-credentials --staging

   When asked for your "git username" and "git password", enter your CNetID

### Grading an assignment

1. Download the repositories you are assigned to grade:

        CNETID=your-cnet-id
        PROJECT=project-id # p1a, p1b, etc.
        
        chisubmit grader create-local-grading-repos $CNETID $PROJECT

4. The repositories will now be in `~/.chisubmit/repositories/cs233-win-15/project-id/`

5. Add comments directly on the code. Use the following format:

        /*** GRADER COMMENT: You forgot to initialize variable 'foo' */

  Or:

        /*** GRADER COMMENT 
         * The following code is wrong for a variety of reasons. Let me tell you why:
         *  - It hurts my eyes
         *  - It offends the order of created things
         *  - It is an aberration unto the Lord
         */

  Any time a penalty is assessed, make sure to include it in the comment:

        /*** GRADER COMMENT 
         *** PENALTY: -10 points
         *
         * ...
         *
         */

6. In the root of each repository, there will be a rubric file. Fill it out with the final points.

7. Validate the rubric with the following command:

        chisubmit grader validate-rubrics $CNETID $PROJECT --only <team-name>

8. Once you're done, `git add` the files you have modified, and commit like this:

        git commit -m "Graded" 

  chisubmit will already set up the repository so a generic author appears on the commit.

9. Once you're done with all the teams assigned to you, push them to the staging server:

        chisubmit grader push-grading-branches $CNETID $PROJECT