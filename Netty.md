jasync-sql is using [netty](https://netty.io/) for its async communication with the database.  
This page will describe the extensions over netty and how the framework is used. 
* Note: Relevant examples here will be in MySQL code but is the same for other drivers.    

The entry point for bootstrapping is `ConnectionHandler` which extends `SimpleChannelInboundHandler`.  
On the `connect()` [method](https://github.com/jasync-sql/jasync-sql/blob/c5279b5774cf52177c81ae7400465b1b7dce6649/mysql-async/src/main/java/com/github/jasync/sql/db/mysql/codec/MySQLConnectionHandler.kt#L78) it inits the `Channel` add all encoders/decoders and itself to handlers list.  
  
In this class, the main method that recieves messages is [`channelRead0()`](https://github.com/jasync-sql/jasync-sql/blob/c5279b5774cf52177c81ae7400465b1b7dce6649/mysql-async/src/main/java/com/github/jasync/sql/db/mysql/codec/MySQLConnectionHandler.kt#L103).  

Over there messages that arrives are already decoded by [`FrameDecoder`](https://github.com/jasync-sql/jasync-sql/blob/c5279b5774cf52177c81ae7400465b1b7dce6649/mysql-async/src/main/java/com/github/jasync/sql/db/mysql/codec/MySQLFrameDecoder.kt#L60) that extends `ByteToMessageDecoder`.  
The actual binary result data is not yet decoded, this is the responsibility of [`BinaryRowDecoder`](https://github.com/jasync-sql/jasync-sql/blob/c5279b5774cf52177c81ae7400465b1b7dce6649/mysql-async/src/main/java/com/github/jasync/sql/db/mysql/binary/BinaryRowDecoder.kt#L15) class.