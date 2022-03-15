Netty 5 Migration Guide
=======================

Buffers
-------
Netty 5 introduces a new Buffer API, that is simpler and safer to use than `ByteBuf`.

**Adaptors**

A set of adaptors are included, which can convert between the two APIs, and allow them to co-exist, until all handles and relevant code has been migrated.

The `ByteBufBuffer.wrap()` method takes a `ByteBuf` instance and returns a `Buffer` - a buffer instance of the new API.
Conversely, the `ByteBufAdaptor.intoByteBuf` method takes a `Buffer` and returns a `ByteBuf`.
Both of these methods will do the conversion in the most efficient way possible, and multiple conversions will undo each other to avoid nesting adaptors.

A `BufferConversionHandler` is also included, which can be inserted into the pipeline between handles that rely on different APIs.
Note that the `BufferConversionHandler` is unable to convert any `ByteBufHolder` or `BufferHolder` objects.
Objects that contain `Buffer` or `ByteBuf` instances will need to be converted with e.g. a custom `MessageToMessageCodec`.

**Changes in API**

The key difference in the new `Buffer` API is that *aliasing* is no longer allowed.
Aliasing is when two or more buffer objects refer to the same underlying memory.
This means that methods like `slice()` and `duplicate()` are no longer available.
On the other hand, the life-cycle handling is simplified, and reference counting can be entirely removed from the API.

Where you would have used `slice()`, `duplicate()`, and their `retain*` variants, and the `retian()` family of methods, you will now instead use `split()`, `readSplit()`, and `copy()`.

The `split` family of methods are similar to `slice()`, except they can only slice at the ends of the buffer, and the returned buffer slice is *removed* from the original buffer, thus preventing aliasing.

The `retain()` and `release()` methods are gone. Buffers instead have a `close()` method, which will be called the end of the lifetime for hte buffer. The buffers implement `AutoCloseable` as a convenience when the scope and lifetime of a buffer is entirely local.

Most places where `retain()` was used were effectively to cancel the effect of an unconditional `release()` in a super-class or sub-class.
In these cases, `split()` can be used instead, since these cases usually involve passing around a readable section of the buffer, and `split()` results in two buffers that must each be closed.

There is a new `send()` method, which can be used to encode in the type system that the "ownership" of a buffer moves from one place to another.
For instance, this is used by the `CompositeBuffer` factory methods to ensure that the composite buffer obtains exclusive access to the component buffers.
This prevents aliasing via buffer composition.

The buffers are now always big-endian, and hte `*LE` accessor methods are gone.
To perform little-endian reads or writes, use the `reverseBytes` methods in `Integer` or `Long`, in conjunction with the big-endian read or write.

ChannelHandler
--------------

Netty 5 greatly simplify the type-hierarchy for `ChannelHandler`s.

### Simplified handler type hierarchy

`ChannelInboundHandler` and `ChannelOutboundHandler` have been merged into [`ChannelHandler`].  [`ChannelHandler`] now has both inbound and outbound handler methods. All outbound methods that took a `ChannelPromise` have been changed to return `Future<Void>`. This change makes usage less error-prone and simplifies the API.

`ChannelInboundHandlerAdapter`, `ChannelOutboundHandlerAdapter`, and `ChannelDuplexHandlerAdapter` have been removed and replaced by [`ChannelHandlerAdapter`].

Because it is now impossible to tell if a handler is an inbound handler or an outbound handler, `CombinedChannelDuplexHandler` has been replaced by [`ChannelHandlerAppender`].

For more information about this change, please refer to [the pull request #1999](https://github.com/netty/netty/pull/1999).

### `channelRead0()` → `messageReceived()`

If you are using [`SimpleChannelInboundHandler`], you have to rename `channelRead0()` to `messageReceived()`.

Future / Promise
----------------

### ChannelFuture / ChannelPromise removal

To simplify the API and type-hierarchy we decided to remove the `ChannelFuture` / `ChannelPromise` (and all it sub-types / implementations) completely. As a replacement `Future<Void>` and `Promise<Void>` are use directly.

### ProgressiveFuture / ProgressivePromise and ChannelProgressiveFuture / ChannelProgressivePromise removal

The support for Progressive*Future / Progressive*Promise was completely removed in netty 5. The reason for this was that while it may have been useful sometimes it also did require that all handlers in the pipeline take special action here if they did chain up promises. This was not really the case and is quite cumbersome to do in reality. 

Due the stated problems we decided that it would be best to just remove this feature all together as there was not much usage of this feature anyway. It is better to not support something at all than have something only work "sometimes". This also means there is less code to maintain.

### VoidChannelPromise removal

In netty 4.1.x it was possible to use the `voidPromise()` method to obtain a special `ChannelPromise` implementation that could be used for various IO operations (like `write`) to reduce the number of objects created. While the motivation of this feature was good it turned out that this special case of a `ChannelPromise` did actually bring a lot of problems:

### API changes to Promise and Future

* The `Future.addListeners()`, `Future.removeListeners()`, and `Future.removeListener()` have been removed. We removed the ability to remove previous added listeners. This feature was not really used and so it allowed us to remove some complexity and remove some API surface.
* A `Future.isFailed()` method has been added, that checks that the future is both completed and failed. This is similar to the existing `Future.isSuccess()` which checks that a future is both completed and successfully so.
* New `Future.map()` and `Future.flatMap()` methods have been added, which makes it easy to compose and create new futures based on existing ones. These methods handle failures and cancellation properly through propagation.
* New methods were added to convert to `CompletionStage` and so make it easier to interopt with other APIs.






