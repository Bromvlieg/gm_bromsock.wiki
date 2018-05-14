A packet object is used to process different content by caching it into a buffer first.

A packet is not always needed, but it is required for writing and reading. To write to the socket, just call a Write* method and then send it using Send* methods from the socket object (e.g. `socket:Send(packet)`, unless you're using streaming mode in which case it will automatically send after each Write* call).

To receive and read data, first call the Receive method on the socket object (e.g. `socket:Receive()`), and then you can read data by using the Read* functions on the packet.

### Constructor
* **BromPacket**( [ _Socket_ ] )
	`Creates a new packet to be send on a Socket`
	* _Socket_: When set, the packet is being send in streaming mode

### Methods
* **Clear**()
	`Clears the input and output buffers`
* **Copy**()
	`returns a copy of this packet`
* **InPos**()
	`Returns the position of the input buffer`
* **InSize**()
	`Returns the size of the input buffer`
* **OutPos**()
	`Returns the position of the output buffer`
* **OutSize**()
	`Returns the size of the output buffer`
* **SetEndian**( number )
	`Set's the endian type of the packet`

#### Reading
* **ReadByte**()
	`Reads a unsigned byte`
* **ReadDouble**()
	`Reads a double`
* **ReadFloat**()
	`Reads a float`
* **ReadInt**()
	`Reads a singed integer`
* **ReadLine**()
	`Reads a string until \r\n, equal to ReadUntil( "\r\n" )`
* **ReadLong**()
	`Reads a signed long`
* **ReadSByte**()
	`Reads an signed byte`
* **ReadShort**()
	`Reads a signed short`
* **ReadString**( [ Length ] )
	`Reads a string with the size of Length`
	* _Length_: When set, uses that number as Length, -1 otherwise
* **ReadStringAll**()
	`Reads the remainder of the packet as one string`
* **ReadStringNT**()
	`Reads a string until a 0-byte`
* **ReadUInt**()
	`Reads a unsigned integer`
* **ReadULong**()
	`Reads a unsigned long`
* **ReadUntil**( string )
	`Reads a string until delimiter`
* **ReadUShort**()
	`Reads a unsigned short`

#### Writing
* **WriteByte**( number )
	`Writes a unsigned byte`
* **WriteDouble**( number )
	`Writes a double`
* **WriteFloat**( number )
	`Writes a float`
* **WriteInt**( number )
	`Writes a singed integer`
* **WriteLine**( string )
	`Writes a string, appending \r\n`
* **WriteLong**( number )
	`Writes a signed long`
* **WritePacket**( packet )
	`Writes the output buffer of the provided packet into the current one`
* **WriteSByte**( number )
	`Writes an signed byte`
* **WriteShort**( number )
	`Writes a signed short`
* **WriteString**( string )
	`Writes a string with it's size`
* **WriteStringNT**( string )
	`Writes a string, appending a 0-byte`
* **WriteStringRaw**( string )
	`Writes the raw string`
* **WriteUInt**( number )
	`Writes a unsigned integer`
* **WriteULong**( number )
	`Writes a unsigned long`
* **WriteUShort**( number )
	`Writes a unsigned short`