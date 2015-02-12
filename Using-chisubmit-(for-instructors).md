This page includes instructions on the `chisubmit` commands during an assignment's lifetime.

## After the submission deadline

The following steps have to be repeated after each "adjusted" deadline, as they will only create the grading repos for the teams that are ready for grading. 

Create the grading repos:

        chisubmit instructor grading create-grading-repos $ASSIGNMENT_ID

Create the grading branches:

        chisubmit instructor grading create-grading-branches $ASSIGNMENT_ID

Assign graders to the submissions:

        chisubmit instructor grading assign-graders $ASSIGNMENT_ID

Use `--avoid-assignment ASSIGNMENT_ID` to avoid assigning the same teams that were assigned to the graders in a previous assignment. Use `--from-assignment ASSIGNMENT_ID` to assign the same teams to the same graders (whenever possible).

Create the grading rubrics:

        chisubmit instructor grading add-rubrics --commit $ASSIGNMENT_ID

Skip the `--commit` option if you don't want the rubrics to be committed to the grading repos (this can be useful to test whether the rubrics are being correctly generated)

Push the grading repos to the staging server:

        chisubmit instructor grading push-grading-branches --to-staging $ASSIGNMENT_ID

## After the graders have finished grading

Pull the grading branches:

        chisubmit instructor grading pull-grading-branches --from-staging $ASSIGNMENT_ID

Collect the grades from the rubrics:

        chisubmit instructor grading collect-rubrics $ASSIGNMENT_ID

Run with `--dry-run` if you just want to check what the grades are, without actually loading them into the chisubmit database.

Check whether all the submissions have been graded:

        chisubmit instructor grading show-grading-status $ASSIGNMENT_ID --by-grader

## Project 1 instructions

Before generating the rubrics, you need to run the tests and load the scores from the tests into chisubmit.

Run the tests with the `run_tests.sh` script from the instructors' repository:

        ./run_tests.sh $COURSE_ID $ASSIGNMENT_ID

This will run the tests 11 times for each team, and will produce a file named `p1X-YYYYMMDD-HHMMSS-grades.csv` (where `X` is `a`, `b`, or `c`, and `YYYYMMDD-HHMMSS` is the date when the file was generated).

Next, load the test scores into chisubmit:

        chisubmit instructor grading load-grades $ASSIGNMENT_ID tests $CSV_FILE team $ASSIGNMENT_ID