Before you get started with Project 1, we suggest you do the following:

* If you're new to Git and GitHub, make sure you read [Using Git and GitHub](Using-Git-and-GitHub) and that you play around a bit with git before you actually set up your repository.

* Make sure you've followed the instructions provided in these pages:
  * [Creating your GitHub repository](Creating-your-GitHub-repository)
  * [Uploading the initial code to your repository](Uploading-the-initial-code-to-your-repository)

* Once you've followed those instructions, double-check that your repository has a single `chirc` directory in it, and that the chirc files are in that directory. If the chirc files (`README`, `src/`, `doc/`, ...) are in the _top level_ of your repository, they will _not_ be graded. Make sure you follow the _exact_ instructions in [Uploading the initial code to your repository](Uploading-the-initial-code-to-your-repository).

* Don't forget that we are providing you with a [solution](https://github.com/uchicago-cs/cmsc23300/blob/master/samples/chirc/project1a-trivial.c) to Project 1a that will _pass_ all the tests (but would get a zero in the design portion of the code). 

* When writing the socket code for your chirc server, make sure you take a look at the [socket samples](https://github.com/uchicago-cs/cmsc23300/tree/master/samples/sockets) covered in class. They can provide a good starting point for writing a multi-threaded server in Project 1b.

* When processing multiple commands in Project 1b, a data structure that can come in handy is a [dispatch table](http://en.wikipedia.org/wiki/Dispatch_table) or [branch table](http://en.wikipedia.org/wiki/Branch_table). You can find some sample code [here](https://github.com/uchicago-cs/cmsc23300/tree/master/samples/dispatch_table).