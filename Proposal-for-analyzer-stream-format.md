The current format used in the analyzer data stream is simply a 16-bit length for each packet, followed by the packet bytes. This format needs to be changed in order to add timestamp data.

Whilst we're changing the format, it would be good to look at how to include other features, and also minimise the number of bytes needed for each packet. There is considerable redundancy in the packet data, and by taking advantage of this we may be able to extend the conditions under which LUNA can maintain a continuous capture.

Key ideas to take advantage of:


* The PID field has 4 redundant bits. There are only 16 PID values, which can be identified from the lower bits. The upper bits are the inverse of the lower ones. We can free up the upper bits for other uses.

* Normally, packets will have valid CRC fields. We can both save bytes, and reduce CPU time needed for validation on the host, if we strip out the CRC fields of valid packets. Packets that fail CRC can be reported specially.

* With the exception of data packets, all packets have a fixed length determined by their PID. We therefore only need to include a length for data packets. The length is at most 1024 bytes, so requires 11 bits to store. Packets with an invalid length can be reported specially.