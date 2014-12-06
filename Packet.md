A packet object is used to process different content by caching it into a buffer first.

There are use cases where a packet isn't needed, you still need this object to send things trough, just call a Write* method and then send it using Send* methods from the socket object ( unless you're using streaming mode in which case it'll automatically sends after each Write* call ).

The same applies to receiving using Read* and Receive* methods.

### Constructor
* **BromPacket**( [ _Socket_ ] )
	`Creates a new packet to be send on a Socket`
	* _Socket_: When set, the packet is being send in streaming mode

### Methods
* **Clear**()
	`Clears the input and output buffers`
* **InPos**()
	`Returns the position of the input buffer`
* **InSize**()
	`Returns the size of the input buffer`
* **OutPos**()
	`Returns the position of the output buffer`
* **OutSize**()
	`Returns the size of the output buffer`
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