## Example of TCP-SACK
SACK is the method of resending only the necessary packets that never reached the receiver. In return, this improves the network’s performance, as fewer packets being retransmitted means a more efficient use of bandwidth. This is especially noticeable for connections using large TCP window sizes.

#### There are two types of SACK options. 
##### 1. SACK-Permitted Option
Only present in the SYN packet and informs the both sides of the connection that it can receive the SACK option, which is a part of the initial connection.According to RFC 2018 -

+-------+------------+ <br/>
| Kind=4 | Length=2 | <br/>
+--------+------------+
##### 2.  SACK Option
 when the receiver gives the sender detailed knowledge of which data has been received, which in return allows the sender to retransmit the missing pieces of data. This will be sent when there is lost data during a packet transfer.According to RFC 2018 - <br/>
                              +-------+------------+ <br/>
                              | Kind=4 | Length=2 | <br/>
                              +--------+------------+ <br/>
+--------+----------+------+ <br/>
|                  Left edge of first block          | <br/>
+--------+----------+-------+ <br/>
|            Left edge of first block                | <br/>
+--------+----------+----------+ <br/>
| ........................\n.............                  | <br/>
+--------+----------+----------+ <br/>
|                  Left edge of first block | <br/>
+--------+----------+----------+ <br/>
|            Left edge of first block | <br/>
+--------+----------+----------+ <br/>


Now take a look at this step-by-step explanation of the SACK process.

#### Step 1
Sender sends 10 segments of data, each containing 100 bytes of data, to a receiver starting with a sequence number of 1000.

#### Step 2
The receiver receives segments 1 through 4 and 6 through 10.

#### Step 3
The receiver then realizes that it is missing some data and sends a TCP ACK segment back to the sender, with a SACK option specifying a left edge of 1400 and a right edge of 1500.

##### Step 4
The sender then retransmits the 5th segment back to the receiver all by itself.

##### Step 5
The receiver receives the 5th segment and sends an acknowledgement packet to the sender informing them that they have now received all of the segments.
