In this part, you need to add to your code in the previous part such that the client and server work even over unreliable networks. The work you will do in this part will be divided into two major parts: retransmissions and out-of-order delivery.

### Retransmissions (60 points)

- Your implementation must start a timeout every time a SYN, data, or FIN segment is sent, and must be able to detect, once the timeout expires, whether the segment was ACK'd or not.
- You do not need to implement an exquisite timeout scheme, but may be awarded extra points if you implement an RTT estimation mechanism.
- If an ACK arrives before the timeout expires, you must cancel the timeout.
- If an ACK does not arrive, you must re-send the packet.
- You will implement the go-back-N retransmission scheme (if sequence number N times out, you must resend all the data after sequence number N).

### Out-of-order delivery (40 points)

- You must buffer packets that arrive out of order, keeping track of their sequence numbers.
- You must send a cumulative ACK when a when a retransmitted packet arrives, completing a "gap" in the buffer.