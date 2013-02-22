To submit Project 1, you must complete the following steps before the deadline (all deadlines specified in the syllabus are at **8pm**). If you are using one of your free extensions, you do not need to inform us beforehand; simply make sure you complete these steps before the extended deadline instead.

1. Tag the version of your code you want us to grade. This is done by using the `git tag` command. If the latest commit in `master` is the one you want us to grade, you can tag it simply by running this:

        git tag p1a

    (for Projects 1b and 1c, use tags `p1b` and `p1c` instead)

    If you want us to grade a different version, select the commit you want us to grade, and use the commit id when running `git tag` (you can see the commit id by running `git log`). For example:

        git tag p1a dcde9e4768c216de738d7d043ea189425c32d3a8

2. Don't forget to push your latest commits to your GitHub repository. You will need to include the `--tags` option so your tags are also pushed:

        git push --tags origin master

3. Use the [grade-single.sh](https://raw.github.com/uchicago-cmsc23300/cmsc23300-2012-winter/master/scripts/grade-single.sh) script to verify that your code was correctly tagged and pushed. In an empty directory, run the following:

        ./grade-single.sh GROUP_NAME p1a 

    This will clone your repository, check out the `p1a` tag, and run the automated tests on that version. If your code was tagged and pushed correctly, you should see the scoring table with your test scores.

    Note: If you see a large warning starting with `You are in 'detached HEAD' state.` while running the `grade-single.sh` script, you can ignore this warning.

4. Fill out the following form to notify us that your code is tagged and ready to be graded: https://docs.google.com/spreadsheet/viewform?formkey=dEFXcllTS1ZrM05RWHdNMklvbVpMdGc6MA#gid=0