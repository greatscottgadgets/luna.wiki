The current format used in the analyzer data stream is a 16-bit length for each packet, followed by the packet bytes. This format needs to be changed, at a minimum in order to add timestamp data.

Whilst we're changing the format, it would be good to look at how to include other features, and also minimize the number of bytes needed for each packet. There is considerable redundancy in the packet data, and by taking advantage of this, we may be able to extend the conditions under which LUNA can maintain a continuous capture, perhaps to the point of doing so indefinitely.

Key ideas to take advantage of:

* Our stream data is sent as payload data to the host using all the normal integrity mechanisms of USB bulk data, so we are free to strip out redundancy and error detection mechanisms from the captured packets, to minimize the bytes needed to store them in the common case where they are valid. We must however include an escape mechanism, to report invalid packets verbatim including all bytes as received on the wire.

* Rather than starting each packet with a length, we can begin each packet with its PID field. With the exception of data packets, all packets in USB have a fixed length, determined by their PID. We therefore only need to include a length after a data PID (`DATA0`, `DATA1`, `DATA2` or `MDATA`). Packets with an invalid length for their PID must be treated as invalid packets.

* One PID value, `0xF0`, is reserved and is not valid on the wire. We can use this PID to indicate that an invalid packet follows. In the case of an invalid packet we must include a length, and all bytes received on the wire including the PID field. This also allows for the case where the reserved `0xF0` PID is actually received on the wire.

* The PID field has 4 redundant bits. There are only 16 PID values, which can be uniquely identified by their lower 4 bits. The upper bits are the inverse of the lower ones and serve as a check. We can free up the upper bits for other uses. Packets whose upper PID bits do not match their lower ones must be treated as invalid packets.

* Normally, packets will have valid CRC fields. We can both save bytes, and reduce CPU time needed for validation on the host, if we strip out the CRC fields of valid packets. This frees up two bytes from data packets, and 5 bits from token packets. Packets that fail CRC must be treated as invalid packets.

* The length of a data packet is at most 1024 bytes, so requires 11 bits to store. We can fit this in one length byte plus the spare nibble of the PID byte.