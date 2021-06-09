This document walks you through the list of notable changes and new features in the major Netty release (since 4.1) to give you an idea to port your application to the new version.

Unlike the changes between 3.x and 4.0, 5.0 did not change a lot although it made quite a bit of breakthrough in its design simplicity.  We tried to make the transition from 4.x to 5.0 as smooth as possible, but please let us know if you encounter any issues during migration.

## Core changes

### Simplified handler type hierarchy

`ChannelInboundHandler` and `ChannelOutboundHandler` have been merged into [`ChannelHandler`].  [`ChannelHandler`] now has both inbound and outbound handler methods.

`ChannelInboundHandlerAdapter`, `ChannelOutboundHandlerAdapter`, and `ChannelDuplexHandlerAdapter` have been deprecated and replaced by [`ChannelHandlerAdapter`].

Because it is now impossible to tell if a handler is an inbound handler or an outbound handler, `CombinedChannelDuplexHandler` has been replaced by [`ChannelHandlerAppender`].

For more information about this change, please refer to [the pull request #1999](https://github.com/netty/netty/pull/1999).

### `channelRead0()` → `messageReceived()`

I know.  It was [a silly mistake](https://github.com/netty/netty/issues/1590).  If you are using [`SimpleChannelInboundHandler`], you have to rename `channelRead0()` to `messageReceived()`.


### ProgressiveFuture / ProgressivePromise and ChannelProgressiveFuture / ChannelProgressivePromise removal

The support for Progressive*Future / Progressive*Promise was completely removed in netty 5. The reason for this was that while it may have been useful sometimes it also did require that all handlers in the pipeline take special action here if they did chain up promises. This was not really the case and is quite cumbersome to do in reality. 

Due the stated problems we decided that it would be best to just remove this feature all together as there was not much usage of this feature anyway. It is better to not support something at all than have something only work "sometimes". This also means there is less code to maintain.

### VoidChannelPromise removal

In netty 4.1.x it was possible to use the `voidPromise()` method to obtain a special `ChannelPromise` implementation that could be used for various IO operations (like `write`) to reduce the number of objects created. While the motivation of this feature was good it turned out that this special case of a `ChannelPromise` did actually bring a lot of problems:

* Each `ChannelHandler` that did add a `ChannelFutureListener` to the promise did have to call `unvoid()` first to ensure that it is safe to add a listener. Missing to do so would lead to a `RuntimeException` once `addListener` was called. 
* wait() / sync() operations were not supported at all.
* Some operations would allow to use the `VoidChannelPromise` and some not.

### Future.addListeners(...) / removeListener(...) / removeListeners(...) removed

We removed the ability to remove previous added listeners. This feature was not really used and so it allowed us to remove some complexity and remove some API surface. 
