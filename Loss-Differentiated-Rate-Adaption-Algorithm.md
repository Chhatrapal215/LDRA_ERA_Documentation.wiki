### LDRA
LDRA is data rate adaption algorithm that perform better especially when network traffic is heavy.

### Motivation #1 Initial Rate Estimation:
Sender based schemes might suffer from their inability to appropriately select a data rate for the very first frame. The  mandatory periodic beacon frame provides an opportunity to estimate the optimal data rate for that first frame without the overhead of RTS/CTS control frames.

### Motivation #2 Benefit of Loss Differentiation:
Loss differentiation is needed to take appropriate actions for each type of loss (congestion or channel degradation).

### Motivation #3 Need for Sender-based Schemes
The  use of RTS/CTS dramatically increases the relative overhead. RTS/CTS control frames should be used only when data frame size is over some threshold. Receiver based data rate adaptation schemes require RTS/CTS control frames. So in order to avoid using RTS/CTS control frames, sender based scheme is used.

### Motivation #4 Retransmission Cost Reduction
If the retransmission is performed at the lowest data rate, it succeeds if the receiver station is still in radio range, although the channel conditions degraded. Therefore, retransmissions cost and efficiency are improved.


***

LDRA mainly consists of three components: 
1. data rate estimation for initial and ongoing transmissions using received signal strength (RSS) from the beacon. 
2. data rate selection for retransmissions after a frame loss.
3. frame loss differentiation with appropriate actions for each type of frame loss.

### 1. Rate estimation:
  Each station periodically listens for a beacon frame that can be used to measure the channel conditions through the signal-to-noise ratio (SNR), the received signal strength (RSS), the frame loss rate, or the error bit rate. Based on such collected information, the station estimates the most appropriate data rate to communicate with the source of the beacon.

### 2. Frame Loss Differentiation:
  When a frame loss occurs for the very first time, the sender retransmits the frame at the lowest data rate, instead of the same rate. Such retransmission at the lowest data rate allows the discrimination based on the following cases: 
* If the receiver is still within the radio range, then the receiver would most likely receive this retransmitted data frame because of the lowest data rate. Thus the sender can receive the acknowledgement and correctly infer that the loss is due to channel degradation. 
* If the retransmitted frame is lost, and no beacon is received during the latest N beacon periods, the sender can correctly infer that the receiver is out of range(for the current channel quality).
* If the retransmission at the lowest data rate is lost, but a beacon frame has been received in the latest N beacon periods, then the sender can infer that the loss is rather due to collisions.

### 3. Reactions to frame loss:
 After a frame is lost, three reactions are proposed to improve network performance upon different loss causes. 

#### Frame loss due to channel degradation: 
Since the loss is not due to a collision, then the sender should not double its contention window as stipulated in IEEE 802.11. Moreover, based on the last frame exchange at the lowest rate, the sender will estimate the new appropriate data rate.

#### Frame loss due to out of range receiver:
The sender will immediately pause its transmission until it detects a new beacon frame. This results in two benefits: 
* it eliminates unnecessary network traffic and therefore reduces collisions.
* it saves power.

#### For the frame loss identified from a collision:
As usual, the sender will invoke, the binary exponential backoff mechanism, but will not decrease the data rate: a lower data rate does not  alleviate collisions. On the contrary, a lower data rate increases radio coverage and thus may worsen interference and collisions. Therefore, the sender should maintain the current data rate after a collision. This is a critical difference from traditional data rate adaptation algorithms without loss differentiation

### Algorithm Flow-Chart
![LDRA FlowChart](https://github.com/Chhatrapal215/LDRA_ERA_Documentation/blob/master/LDRA-FLow.png)
