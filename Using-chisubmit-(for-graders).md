This page includes some basic instructions for graders on how to use `chisubmit`.

1. The instructor will send you a YAML file. Run the following:

        chisubmit course-install --make-default cmsc23300.yaml

2. Make sure you've added your SSH key to GitHub (https://github.com/settings/ssh)

3. Download the repositories you are assigned to grade:

        CNETID=your-cnet-id
        PROJECT=project-id # p1a, p1b, etc.
        MYTEAMS=$(chisubmit admin-list-grader-assignments p1a --grader $CNETID)
        
        # Sync grading repositories
        for $TEAM in $MYTEAMS; 
        do 
            echo "Downloading $TEAM" 
            chisubmit gradingrepo-sync $TEAM 
            echo "Pulling grading branch from staging server"
            chisubmit gradingrepo-pull-grading-branch --checkout --staging $TEAM $PROJECT
        done

4. The repositories will now be in `~/.chisubmit/repositories/cmsc23300-2014`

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

        chisubmit gradingrepo-validate-rubric <team-name> $PROJECT

8. Once you're done, `git add` the files you have modified, and commit like this:

        git commit -m "Graded" --author "CS233 Grader <do-not-email@cs.uchicago.edu>"

9. Once you're done with all the teams assigned to you, push them to the staging server:

        for $TEAM in $MYTEAMS; 
        do 
            echo "Pushing grading branch for $TEAM" 
            chisubmit gradingrepo-push-grading-branch --staging $TEAM $PROJECT
        done
