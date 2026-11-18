Java 24 integrated [JEP 498](https://openjdk.org/jeps/498) and started printing warnings to the console, when `sun.misc.Unsafe` memory-access methods are first used.

Netty has historically been relying on these methods to more efficiently work with native (off-heap) memory.
This means applications that use Netty, and run on Java 24 or greater, may see these warnings.

## Recommended settings for Netty 4.2 on Java 25+

On Java 25 and newer, Netty 4.2 does not use `sun.misc.Unsafe` by default. Grant Netty native access, so it can allocate and free direct memory with `malloc` and `free`:

```
--enable-native-access=ALL-UNNAMED
```

Use `--enable-native-access=io.netty.common` instead when Netty is on the module path. For an executable JAR started with `java -jar`, the manifest attribute `Enable-Native-Access: ALL-UNNAMED` does the same.

If native access cannot be granted, set this instead:

```
-Dio.netty.ignoreExpensiveClean=true
```

Without native access, Netty falls back to shared memory segment arenas (see below). Since Netty 4.2.11 ([PR #16443](https://github.com/netty/netty/pull/16443)), unpooled direct buffers (e.g. from `UnpooledByteBufAllocator` or `Unpooled.directBuffer()`) do not free their native memory on `release()` in this mode; it is freed only after the GC collects the buffer. With a GC that runs rarely, such as SerialGC in a small container, memory keeps growing until the container is OOM-killed ([#16606](https://github.com/netty/netty/issues/16606)). `-Dio.netty.ignoreExpensiveClean=true` makes these buffers free their memory on `release()` again, at the cost of a thread-local handshake per release. GraalVM native images never use the `malloc`/`free` mechanism, so the same applies to them.

Setting both is harmless: with native access granted, `io.netty.ignoreExpensiveClean` has no effect.

## Netty 4.1 and Unsafe

To avoid these warnings being printed when using Netty 4.1, users have to explicitly allow Unsafe memory access using the following command line argument for the JVM:

```
--sun-misc-unsafe-memory-access=allow
```

### Netty 4.1.120 and 4.1.121

Netty 4.1.120 and 4.1.121 disabled its use of `sun.misc.Unsafe` by default when running on Java 24 or greater ([PR #14943](https://github.com/netty/netty/pull/14943)), to avoid these warnings showing up for our users.

This changed default is reverted in Netty 4.1.122 ([PR #15296](https://github.com/netty/netty/pull/15296)), so the behavior is restored to what it was in Netty 4.1.119.

The reason we decided to revert the change in behavior is that 1) the performance regression was greater than anticipated, and 2) making use of JNI (such as when using our native transports or native TLS implementation) produced a similar warning, but with no way for us to work around it in the Netty 4.x versions.

## Netty 4.2 and Unsafe

Netty 4.2.0 and 4.2.1 take no special precautions, and produce warnings the same as Netty 4.1 (excluding 4.1.120 and 4.1.121) does.

Netty 4.2.2 and newer adds support for using `MemorySegment` APIs to avoid relying on `Unsafe`.
The memory segment support comes in two variants:

1. **Preferred:** Linking directly to the system `malloc` and `free` functions. ([PR #15366](https://github.com/netty/netty/pull/15366))
   * This mechanism is supported from Java 24 onwards, but it requires native access to be enabled.
   * To enable native access, the JVM must be launched with this command line argument:
   * `--enable-native-access=io.netty.common`
   * This mechanism is available since Netty 4.2.3.
   * This mechanism is the preferred way, because it has the least amount of overhead when allocating and deallocating.
2. **Fallback:** Using shared memory segment arenas. ([PR #15231](https://github.com/netty/netty/pull/15231))
   * This mechanism does not require native access.
   * However, due to JDK bugs, it can only be used from Java 25 onwards ([PR #15338](https://github.com/netty/netty/pull/15338))
   * This mechanism is available since Netty 4.2.2.
   * This mechanism is the last resort fall-back because it does not require native access. However, releasing shared arenas is expensive because it involves thread-local handshakes (a cheaper form of safepoint) and JIT de-optimization.

## What Netty uses Unsafe for

Netty and its native transports need native (off-heap) memory to move data faster to and from the operating system, i.e. without copying data into and out of the heap as well.

To effectively work with native memory, Netty needs a way to not only allocate memory, but also deallocate it as soon as it's done using it. Netty needs `Unsafe` to access the cleaner instance inside the direct `ByteBuffers`. The cleaner is the mechanism used to deallocate the memory in direct `ByteBuffer` instances.

When `Unsafe` is not available to Netty, then the `ByteBuffer` cleaner is also not available to Netty, and it instead has to rely on the garbage collector for releasing the memory.

The garbage collector runs in response to heap memory pressure, but direct buffers do not produce much memory pressure on the heap. This causes native memory to be released after a greater delay than strictly necessary, which in turn increases memory usage. The JDK attempts to work around this by occasionally running the garbage collector explicitly when allocating new direct `ByteBuffer` instances, and then sleeping for 100 milliseconeds.

This behavior, the increased explicit GC and the 100 milliseconds sleep, is unacceptable to Netty. We cannot accept sleeping or any other blocking operation in the event loop thread.

For this reason, Netty will use heap buffers by default when the direct `ByteBuffer` cleaner is not available.

As a consequence, heap usage can be greatly increased on systems where `Unsafe` is not available, and the time and CPU resources spent on garbage collection likewise increase, with reduced system-wide performance as a result.