# Archive of News

## Mar 10, 2011
**protobuf-c 0.15** is released. This is a bug-fix release.

- make protobuf_c_message_init() into a function (Issue #49, daveb)
- Fix for freeing memory after unpacking bytes w/o a default-value. (Andrei Nigmatulin)
- minor windows portability issues (use ProtobufC_FD) (Pop Stelian)
- --with-endianness={little,big} (Pop Stelian)
- bug setting up values of has_idle in public dispatch, make protobuf_c_dispatch_run() use only public members (daveb)
- provide cmake support and some Windows compatibility (Nikita Manovich)

## Aug 25, 2010
**protobuf-c 0.14** is released. It breaks binary and generated-source compatibility: you must re-run protoc-c to generate new .pb-c.h and .pb-c.c files.

- build fix (missing dependency in test directory)
- add generation / installation of pkg-config files. (Bobby Powers)
- support for packed repeated fields (Dave Benson)
- bug in dsk_dispatch_close_fd(), which usually only showed up in later function calls.
- support for deprecated fields -- enable a GCC warning if a field has the "deprecated" option enabled. (Andrei Nigmatulin)
- hackery to try to avoid touching inttypes.h on windows ( Issue #41 )
- fix for protobuf_c_message_unpack() to issue error if any "required" field is missing in input stream. (Andrei Nigmatulin)

## May 5, 2010
- 0.14 beta0 has experimental support for packed-repeated fields. Testers appreciated!

## Apr 27, 2010
- I've created a discussion group for protobuf-c; the main protobuf discussion group is too noisy for me to keep up with. It is here: http://groups.google.com/group/protobuf-c/

## Mar 17, 2010
**protobuf-c 0.13** is released

- Fix for when the number of connections gets too great in RPC. (Leszek Swirski) ( issue #32 )
- Add --disable-protoc to only build libprotobuf-c (daveb)
- Bug fixes for protobuf_c_enum_descriptor_get_value_by_name() and protobuf_c_service_descriptor_get_method_by_name()
- use generated initialization function from protobuf_c_message_unpack(), a small optimization (daveb) implement protobuf_c_{client,server}_set_error_handler()

## Jan 24, 2010
**protobuf-c 0.12** is released

- fixes some compilation bugs and big-endian platform issues (thanks, everyone!)
- adds protobuf_c_message_init() (thanks to Andrei Nigmatulin for this work)

## Jun 11, 2009

**protobuf-c 0.11** is released.
- mostly compilation fixes for new versions of g++ and protobuf, and a few other compilation issues (e.g. const correctness)  (Many thanks to dcreager, XXX name others)
- handle a few integer overflow situations a little better (unlikely to occur -- requires unpacking a huge message)
- no binary or source incompatibilities -- don't bother upgrading unless you are experiencing build problems

## Apr 4, 2009

**protobuf-c 0.10** is released (don't ask about 0.9...)
- several bug fixes for corruption and build issues
- numerous fixes to the RPC system
- **generated source-incompatibility for service/rpc users**:  you must re-run protoc-c (those using 0.9 or 10beta already have the new code-generator).
- credits: (thanks!)
- Jason Lunz for his allocation failure fixes (including excellent [test code](http://code.google.com/p/protobuf-c/source/diff?spec=svn173&r=173&format=side&path=/trunk/src/test/test-generated-code2.c))
- Landon Fuller for his corruption [test-cases](http://code.google.com/p/protobuf-c/issues/detail?id=16&can=1) and [fixes](http://code.google.com/p/protobuf-c/source/diff?spec=svn181&r=181&format=side&path=/trunk/src/google/protobuf-c/protobuf-c.c).

## Jan 29, 2009

**protobuf-c 0.8** is released
- bugs fixed in service invocation; handle NULL in certain required fields (issues 12 and 13)
- An [is included, with tests and examples.  It's in beta, so be a little careful.

## Dec 17, 2008

*protobuf-c 0.7* is released.  This is a bug fix release, it does not break any compatibility.

Bugs fixed:
- fixes minor compilation issues (see issues 10 and 11 in the tracker)
- fixes a long-standing memory leak where unknown fields are not freed by `free_unpacked()`

## Nov 30, 2008

*protobuf-c 0.6* is released.  It breaks binary and generated-source compatibility:  you must re-run protoc-c to generate new .pb-c.h and .pb-c.c files.

The new features of 0.6 are:
- [Default_Values default values](RPC_System]) now set correctly
- For each message type, we generate a `message__init(Message *)` function.  This function never allocates memory, and is equivalent to using the `MESSAGE__INIT` macro.