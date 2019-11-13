### ERA
This algorithm utilizes a strategy named “**fragmenting**” to discriminate the loss causes. It takes into account operations effective in both channel degradation and collision environments.

### Motivation
1. When wireless channel supports a constant rate in a stable environment, the rate should be kept unchanged as long as possible. A higher rate results in frame loss; but a lower rate underutilizes network resource;
2. In channel degradation, the data rate should be decreased to improve SNR;
3. In case of collision, the rate should not be changed and short retransmission is helpful in reducing collision probability.


***

### ERA operating Procedures

1. A station starts its transmission at the intermediate rate (e.g. 24 Mbps for 802.11g).
2. If this station transmits **Threshold_incr** consecutive frames successfully, it increases its data rate to the higher rate.
3. If the transmission at this new higher data rate succeeds, the station resets **Threshold_incr** for this new rate.
4. However, if the transmission fails at the new higher data rate, the data rate falls back to the prior rate immediately and the station doubles its **Threshold_incr**.
5. During normal transmission (not at the new increased rate), if a data frame loss happens, the lost data frame is fragmented into two fragments: one short of **Frag_len** bytes and the other with the rest of the lost frame. The short one is retransmitted first still at the failure date rate.
6. If the retransmission of this short fragment succeeds, the data rate keeps no change. But **Threshold_incr** is reset.
7. If retransmission of this short fragment fails at the failing rate, it is retried then at the lowest
rate (e.g. 6 Mbps). If it still fails, **Threshold_incr** is reset and the data rate keeps no change. The retransmission repeats with fragments at the same date rate till it’s successful or timeout.
8. If the short fragment succeeds in transmission at the lowest data rate, the received signal strength of its ACK frame is measured and compared with that of last received ACK. If their values are not different enough for two levels of rate, the data rate keeps no change and so does **Threshold_incr** .
Or, the data rate is decreased to lower level and **Threshold_incr** is reset.


***

### Channel Diagnosis

When a frame loss happens and if the failure data rate is not the new rate just upgraded upon **Thresholdincr** , we need to differentiate the loss causes: either channel degradation or network congestions.
ERA uses “fragmenting” strategy to achieve such differentiation. In detail, the lost frame is fragmented into two fragments: one short fragment of **Fraglen** bytes and the other fragment of the rest of the lost frame. Then, the short fragment is retransmitted at the failure rate to probe the channel.

#### Network Congestion
* If the transmission of this short fragment succeeds, the frame loss is justified from collision because this short fragment is at the same rate as the lost frame.
* If the short fragment still fails at that rate, this fragment is directly retried the lowest rate. 
* If it still fails, this failure is inferred from collision also, because it should succeed at the lowest rate (the most robust modulation) if the frame loss is caused by channel degradation. 
* However, if it succeeds at the lowest rate, it is not by itself sufficient to justify the loss from channel degradation, because it is still possible that the last two failures are from collision.
* If the difference between the received signal strength of the ACK frame to this successful short fragment at the lowest rate and that of prior ACKs is not big enough for a lower data rate, the frame loss is still inferred from network congestion.

#### Channel Degradation
* If the difference between the received signal strength of the ACK frame to the successful short fragment at the lowest rate and that of previous ACKs is big enough to decease rate to the lower rate, the frame loss is assumed to be caused by channel degradation.


***

### Data Rate and Thresholdincr Updates
* If a frame loss is diagnosed from collision, the rate does not change; but Thresholdincr is reset to its initial value so that higher rate might be explored quickly. 
* However, if the frame loss is inferred from channel degradation, the rate decreases to the lower level and Thresholdincr is reset.


***

### Retransmission Analysis

#### Smaller Frame Length for retransmission
The core idea in our proposed ERA is to fragment the lost frame: the first fragment is much smaller than the second. A very short frame length increases the likelihood of a successful retransmission and allows the diagnostic of a loss. Benefits of fragmentation:
1. **Better retransmissions:** If a loss was due to a collision, a fragmented retransmission is more likely to be successful because a shorter frame results in a shorter period of vulnerability. Therefore, a shorter frame has a lower probability of collision.
2. **Loss diagnosis:** If the tiny first fragment is successfully acknowledged, it means the loss happened due to collisions.

#### Rate Selection for Retransmissions:
The retransmission discussed here refers to the very first
retransmission immediately after a frame loss. Current schemes select the data rate after a frame loss
following two strategies. The first strategy consists of maintaining the same rate for the first retransmission
and then decreasing the data rate in case of failure. In general, rate adaptation schemes without loss
differentiation adopt this strategy. The other strategy uses the lowest (basic) data rate for retransmissions.




