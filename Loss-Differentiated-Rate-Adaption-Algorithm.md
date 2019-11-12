### LDRA
LDRA is data rate adaption algorithm that perform better especially when network traffic is heavy.
1. Before transmitting, a station estimates the channel quality by monitoring the periodic beacon frame.
2. In case of a frame loss:
* When the station experiences a frame loss not due to collisions, LDRA recovers with adopting the lowest data rate retransmission, and freezes the binary exponential back-off (no collisions). 
* For a loss due to collisions, the data rate is not decreased as a lower data rate would increase radio reception range and thus may worsen congestion (increase collisions).

### Motivation #1

