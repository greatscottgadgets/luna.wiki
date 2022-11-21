The current format used in the analyzer data stream is a 16-bit length for each packet, followed by the packet bytes. This format needs to be changed, at a minimum in order to add timestamp data.

Whilst we're changing the format, it would be good to look at how to include other features, and also minimize the number of bytes needed for each packet. There is considerable redundancy in the packet data, and by taking advantage of this, we may be able to extend the conditions under which LUNA can maintain a continuous capture, perhaps to the point of doing so indefinitely.

## Possible optimisations

* Our stream data is sent as payload data to the host using all the normal integrity mechanisms of USB bulk data, so we are free to strip out redundancy and error detection mechanisms from the captured packets, to minimize the bytes needed to store valid packets. We must however include an escape mechanism, to report invalid packets verbatim including all bytes as received on the wire.

* Rather than starting each packet with a length, we can begin each packet with its PID field. With the exception of data packets, all packets in USB have a fixed length determined by their PID. We only need to include a length with `DATA0`, `DATA1`, `DATA2` or `MDATA` packets. Packets with an invalid length for their PID must be treated as invalid packets.

* One PID value, `0xF0`, is reserved and not valid on the wire. We can use this PID to indicate that an invalid packet or other event follows. In the case of an invalid packet we must include a length, and all bytes received on the wire including the PID field. This also allows for the case where the reserved PID is actually received on the wire.

* The PID field has 4 redundant bits. There are only 16 PID values, which can be uniquely identified by their lower 4 bits. The upper bits are the inverse of the lower ones and serve as a check. We can free up the upper bits for other uses. Packets whose upper PID bits do not match their lower ones must be treated as invalid packets.

* Normally, packets will have valid CRC fields. We can both save bytes, and reduce CPU time needed for validation on the host, if we strip out the CRC fields of valid packets. This frees up two bytes from data packets, and 5 bits from token packets. Packets that fail CRC must be treated as invalid packets.

* The length of a data packet is at most 1024 bytes, so requires 11 bits to store. We can fit this in one length byte plus the spare nibble of the PID byte, whilst still having one further bit spare.

## Timestamping

Normally, the host will be sending start-of-frame (SOF) packets at an interval of either 1000 Hz (full speed) or 8000 Hz (high speed). It makes sense to optimize our timestamp storage around this pattern, and furthermore to do so specifically for the high speed case, as that is where we must be most concerned about overhead. 

We can timestamp each packet relative to the last SOF packet. The analyzer runs on a 60MHz clock, so there are ~7500 clock cycles between HS microframes. A 13-bit timestamp with a range of 8192 cycles would be sufficient to timestamp any packet relative to the last microframe SOF.

Where a longer time has elapsed, we can set the maximum representable value of 8191 in this 13-bit timestamp, and then include a wider timestamp after it. If this occurs, it follows that the bus must be quiet, so the additional bytes required are of little concern.

A neat solution is possible for storing a 13-bit timestamp. For all token PIDs, which are the types that can start a transaction, there is a 5-bit CRC field. We do not need to retain validated CRCs, so we can replace this field with the first 5 bits of the timestamp. We then only need one additional byte to timestamp these packets.

For all other packets, there is a further timing constraint: they must follow the previous packet in a transaction within a specified time. The standard specifies the maximum end-to-end delay for HS in section 7.1.19.2. A response starting within 736 bit times must be accepted, and a response staring later than 816 bit times must be rejected. The latter corresponds to 102 cycles for us, so an 8-bit timestamp is sufficient. If a response is received any later than this, it must be treated as an invalid packet.

As such, only a single byte needs to be added to each valid packet for timestamping.

## Proposed scheme

#### Token packets (SOF, SETUP, IN, OUT, PING, SPLIT)
| Byte | 0 | 1 | 2 | 3 |
|--|--|--|--|--|
| Data | pid[3:0], flags | payload[10:3] | payload[3:0], timestamp[12:8] | timestamp[7:0] |

#### Data packets (DATA0, DATA1, DATA2, MDATA)
| Byte | 0 | 1 | 2 - N | N + 1 |
|--|--|--|--|--|
| Data | pid[3:0], flag, length[10:8] | length[7:0] | data bytes | timestamp[7:0] |

#### Handshake packets (ACK, NAK, STALL, NYET, ERR)
| Byte | 0 | 1 |
|--|--|--|
| Data | pid[3:0], flags | timestamp[8:0] |

#### Invalid packets

| Byte | 0 | 1 | 2 | 3 - N | N + 1 | N + 2 |
|--|--|--|--|--|--|--|
| Data | pid[3:0] = 0 (RSVD), flags | length[15:8] | length[7:0] | packet bytes | timestamp[15:8] | timestamp[7:0] |
