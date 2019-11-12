### ERA
This algorithm utilizes a strategy named “fragmenting” to discriminate the loss causes. It takes into account operations effective in both channel degradation and collision environments.

### Motivation
1. When wireless channel supports a constant rate in a stable environment, the rate should be kept unchanged as long as possible. A higher rate results in frame loss; but a lower rate underutilizes network resource;
2. In channel degradation, the data rate should be decreased to improve SNR;
3. In case of collision, the rate should not be changed and short retransmission is helpful in reducing collision probability.

### ERA operating Procedures

1. A station starts its transmission at the intermediate rate (e.g. 24 Mbps for 802.11g).
2. If this station transmits Threshold_incr consecutive frames successfully, it increases its data rate to the higher rate.
3. If the transmission at this new higher data rate succeeds, the station resets Threshold_incr for this new rate.
4. However, if the transmission fails at the new higher data rate, the data rate falls back to the prior rate immediately and the station doubles its Threshold_incr.
5. During normal transmission (not at the new increased rate), if a data frame loss happens, the lost data frame is fragmented into two fragments: one short of Frag_len bytes and the other with the rest of the lost frame. The short one is retransmitted first still at the failure date rate.
6. If the retransmission of this short fragment succeeds, the data rate keeps no change. But Threshold_incr is reset.
7. If retransmission of this short fragment fails at the failing rate, it is retried then at the lowest
rate (e.g. 6 Mbps). If it still fails, Threshold_incr is reset and the data rate keeps no change. The retransmission repeats with fragments at the same date rate till it’s successful or timeout.
8. If the short fragment succeeds in transmission at the lowest data rate, the received signal strength of its ACK frame is measured and compared with that of last received ACK. If their values are not different enough for two levels of rate, the data rate keeps no change and so does Thresholdincr.
Or, the data rate is decreased to lower level and Thresholdincr is reset.
