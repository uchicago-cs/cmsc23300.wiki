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

## Project 1 instructions


