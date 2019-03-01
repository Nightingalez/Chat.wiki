# Documentation regarding the client

For the client, the group has included four different libraries, namely the iostream, the string.h, the winsock.h, and the stdio.h. 

Additionally, a series of char variables were defined and initialized with varying amounts of values (ranging from 30 to 300) in order to make the client work. Those char string variables were designed for the name of the user, the total length of characters for the message/entry that will be written in the console window, as well as a data buffer.

Two functions have been implemented: one of void type (for the actual messaging) and one of integer type (for the socket connection stage). In the integer function there have also been implemented two warning boxes in case of errors related to either the sockets or to the server connection.