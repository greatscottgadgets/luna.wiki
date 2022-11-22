The current format used in the analyzer data stream is a 16-bit length for each packet, followed by the packet bytes. This format needs to be changed, at a minimum in order to add timestamp data.

Whilst we're changing the format, it would be good to look at how to include other features, and also minimize the number of bytes needed for each packet. There is considerable redundancy in the packet data, and by taking advantage of this, we may be able to extend the conditions under which LUNA can maintain a continuous capture, perhaps to the point of doing so indefinitely.

## Possible optimisations

* After packets are validated, we can strip out fields used for error detection, to minimize the space needed to store them. The removed fields can be reconstructed at the host if required. Invalid packets must be stored in full exactly as received on the wire.

* Rather than prepending each packet with a length, we can begin each packet with its PID field. With the exception of data packets, all USB packets have a fixed length determined by their PID. We only need to include the length of data packets. Received packets with the wrong length for their PID must be stored as invalid packets.

* One PID value is reserved and not valid on the wire. We can use this value to indicate that an invalid packet or other event follows. Received packets with this PID value must be stored as invalid packets.

* The PID byte has 4 redundant bits. There are only 16 PID values, each of which can be uniquely identified by either their upper or lower 4 bits. The other bits are the inverse, and are used for error detection. When storing the PID of a validated packet we need only use 4 bits. Received packets with invalid PID bytes must be stored as invalid packets.

* Normally, packets will have valid CRC fields. We can both save bytes, and reduce CPU time needed for validation on the host, if we strip out the CRC fields of valid packets. This frees up two bytes from data packets, and 5 bits from token packets. Received packets that fail CRC checks must be stored as invalid packets.

* The length of a data packet is at most 1024 bytes, so requires 11 bits to store. We can fit this in one length byte plus the spare nibble of the PID byte. Data packets that exceed the maximum valid length must be stored as invalid packets.

## Timestamping

Normally, the host will be sending start-of-frame (SOF) packets at an interval of either 1000 Hz (full speed) or 8000 Hz (high speed). It makes sense to optimize our timestamp storage around this pattern, and furthermore to do so specifically for the high speed case, as that is where we must be most concerned about overhead. 

We can timestamp each packet relative to the last SOF packet. The analyzer runs on a 60MHz clock, so there are ~7500 clock cycles between HS microframes. A 13-bit timestamp with a range of 8192 cycles would be sufficient to timestamp any packet relative to the last microframe SOF.

Where a longer time has elapsed, we can set the maximum representable value of 8191 in this 13-bit timestamp, and then include a wider timestamp after it. If this occurs, it follows that the bus must be quiet, so the additional bytes required are of little concern.

A neat solution is possible for storing a 13-bit timestamp. For all token PIDs, which are the types that can start a transaction, there is a 5-bit CRC field. We do not need to retain validated CRCs, so we can replace this field with the first 5 bits of the timestamp. We then only need one additional byte to timestamp these packets.

For all other packets, there is a further timing constraint: they must follow the previous packet in a transaction within a specified time. The standard specifies the maximum end-to-end delay for HS in section 7.1.19.2. A response starting within 736 bit times must be accepted, and a response staring later than 816 bit times must be rejected. The latter corresponds to 102 cycles for us, so an 8-bit timestamp is sufficient. If a response is received any later than this, it must be treated as an invalid packet.

As such, only a single byte needs to be added to each valid packet for timestamping.

## Non-packet events

In addition to packets, the analyzer may report other events, such as:

- Bus resets
- Speed changes
- Errors reported by PHY
- Buffer filled on the analyzer
- Trigger events

The stream format should allow for currently required event types with scope for other types to be added in future.

## Proposed scheme

#### Token packets (SOF, SETUP, IN, OUT, PING, SPLIT)
| Byte | 0 | 1 | 2 | 3 |
|--|--|--|--|--|
| Data | pid[3:0], flags | payload[10:3] | payload[2:0], timestamp[12:8] | timestamp[7:0] |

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

The reserved PID can also be used for other types of events, with flag bits used to identify the event type and bytes to follow.