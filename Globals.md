### Factory Functions
* **BromSock**( [ protocol ] )
	see [Socket](Socket)
* **BromPacket**( [ _Socket_ ] )
	see [Packet](Packet)

### Socket Types ( see **BromSock()** )
* **BROMSOCK_TCP**
	`The socket will use TCP`
* **BROMSOCK_UDP**
	`The socket will use UDP`

### Endian Types ( see **Packet::SetEndian()** )
* **BROMSOCK_ENDIAN_SYSTEM**
	`Use the current platform endian (windows uses little endian)`
* **BROMSOCK_ENDIAN_BIG**
	`use big endianness`
* **BROMSOCK_ENDIAN_LITTLE**
	`use little endianness`