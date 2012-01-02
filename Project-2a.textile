In this part, you need to do everything that is required to make the client and server programs work in the reliable mode. Thus, you need not worry about dropped packets, reordering, retransmissions, timeouts in the code for this milestone.

The point weights for this project (out of 100) are the following:

* Connection establishment: 25 points
* Sending/receiving data (handling sequence numbers, acknowledgements, etc.): 25 points
* Sliding window: 25 points
* Connection tear down: 25 points

We suggest that you start by implementing a solution that does not use sliding windows. If you use arbitrarily large send/receive buffers (e.g., in the order of hundreds or thousands of KBs) and disregard the advertised window, you should still be able to develop and test the other three parts of the project using the provided sample client/server with small files. Then, once connection establishment, sending/receiving data, and connection teardown are working, you should move on to adding the sliding window algorithm.

Take into account that you should only have to modify file @transport.c@ to complete this project. If you find you are making substantial changes to other files, you're probably overthinking the problem.
