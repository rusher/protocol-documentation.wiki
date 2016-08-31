Welcome to the MariaDB protocol documentation wiki!

# Command 

There is 2 kind of commands : Standard and compressed.

## Standard command

Packets send to server have a limited size of 16 Mbytes + 4 bytes.
if the size of the command exceeds 16 Mbytes, it will be sent in several packets.
The maximum size of packet is set by server variable @@max_allowed_packet.

### Packet description

|3 byte unsigned numeric*| packet size|
|1 byte| sequence number starting with 0|
|X byte| data|
* All numerics are stored in Big Endian way. 
 
If the variable @@max_allowed_packet has a lower value 16Mbytes, like the default value 4Mbytes, the size of a packet can not exceed this value + 4 bytes. If a packet is send exceeding this size, the connection will be closed.

Data can be split into multiple packet. 
Exemple : send a 40Mb data : 
first packet : 
{{{
ff ff ff 00 ....
^^ ^^ ^^---------- packet length  : 16Mbyte
         ^^------- sequence value : 0
}}}

Second packet  
{{{
ff ff ff 01 ....
^^ ^^ ^^---------- packet length  : 16Mbyte
         ^^------- sequence value : 1
}}}

Third packet  
{{{
00 00 80 02 ....
^^ ^^ ^^---------- packet length  : 8Mbyte
         ^^------- sequence value : 2
}}}
