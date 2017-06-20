Many of the entities in a ChannelElements network have identifiers:  channels, participants, etc.

These are each identified using a 160-bit [Ethereum](./https://www.ethereum.org/) address.  There are several libraries to create such addresses, but they are essentially random numbers with cryptographically strong randomness and enough bits to make a collision (two addresses being the same) vanishingly small.

When carried in a binary format (such as in the header of a [Channel Message](./Channel-Messages) to identify a channel or sender), an address is encoded as 20 bytes in big-endian order.

When carried in a textual format (such as within the JSON details for some [control channel messages](./Control-Channel-Messages), the address is sent using conventional hexadecimal notation -- "0x" followed by 40 hexadecimal characters representing the 160 bits in big-endian order, such as "0x123f681646d4a755815f9cb19e1acc8565a0c2ac".