# HTTP/2 API consolidation

## Description
Netty currently contains 3 different APIs that can be used for HTTP/2. Each of these APIs is layered on top of the other. We would like to merge these APIs to provide one way to handle HTTP/2 in the future (as part of Netty 5) and so also stabilise the API.

## Expected outcomes/benefits/deliverables*
* Merge multiple APIs to provide a stable and unified way to use HTTP/2
* Eliminate code duplication
* Stabilize API


## Related resources
* RFC: https://tools.ietf.org/html/rfc7540
* HTTP APIs: 
    * https://github.com/netty/netty/blob/netty-4.1.33.Final/codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java
    * https://github.com/netty/netty/blob/netty-4.1.33.Final/codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java
    * https://github.com/netty/netty/blob/netty-4.1.33.Final/codec-http2/src/main/java/io/netty/handler/codec/http2/Http2MultiplexCodec.java
* Netty issue: https://github.com/netty/netty/issues/8552


## Skills required
* Familiar with Java
* Familiar with HTTP/2

## Potential mentors
Norman Maurer

## Expected difficulty
Medium



# Regression testsuite

## Description
Netty currently contains a mix of unit tests and integration tests which are run as part of PR validations but also nightly. While this helped us to ensure we did not add any regressions in terms of functionality it does not help to catch other type of regressions like:

* memory leaks (native and non-native)
* memory overhead
* allocation increasement
* GC pressure

To help us detect these type of problems we would like enhance the current test suite to include tests / tools that help us to ensure we do not regress in the above mentioned cases.

## Expected outcomes/benefits/deliverables
* Be able to run test suite as part of CI builds and fail the build if a regression is detected
* Generate graphs that show trends related to allocations / memory usage etc


## Related resources
* https://github.com/CodingFabian/allocation-tracker
* https://github.com/jvm-profiling-tools/async-profiler

## Skills required
* Familiar with Java
* Familiar with test frameworks
* Familiar with docker

## Potential mentors
Norman Maurer

## Expected difficulty
Medium
