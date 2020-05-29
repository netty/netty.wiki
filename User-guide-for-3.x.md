## This page needs work!

Please read [this](http://netty.io/3.8/guide/) until the user guide is moved to the wiki.

There is a bug in section [1.6 Writing a Time Client](http://netty.io/3.8/guide/#start.9), the TimeClientHandler.java should transfer received signed int to "unsigned int".
```
     @Override
         public void messageReceived(ChannelHandlerContext ctx, MessageEvent e) {
         ChannelBuffer buf = (ChannelBuffer) e.getMessage();
         long currentTimeMillis = buf.readInt();
         currentTimeMillis = currentTimeMillis >= 0 ? currentTimeMillis : 
        	 currentTimeMillis & 0x0FFFFFFFFL;
         currentTimeMillis = (currentTimeMillis - 2208988800L) * 1000L;
         System.out.println(new Date(currentTimeMillis));
         e.getChannel().close();
     }
```