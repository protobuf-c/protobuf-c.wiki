# Introduction

protobuf-c is a C binding for Google's
[Protocol Buffers](http://code.google.com/p/protobuf/)
(aka protobuf) library and code generator.

The overall [design](Design) is similar to the C++ structure,
except we try to generate as little code as possible.

# Compilation and Installation

This is an automake project, so to build it use something like:

```bash
./configure --prefix=$HOME/install
make
make install
```

To install into `/usr` like a normal package would, use `--prefix=/usr`.

# Getting Started

It might be easiest to learn with a few [examples](Examples).

To use the system, you should read more
about [the code we generate](Generated-Code).
To understand how the generated code works,
read about [the protobuf-c library]

# Status

- The message serialization and deserialization code has been thoroughly
  tested.
- Still designing the Service stuff, so be careful about using it.
- Need to decide what to do about extensions
- Need to decide whether to handle groups.

# Caveats

Some binary compatibility changes are expected in pre-1.0 versions and by definition
between major releases; so make sure you are linking to the protobuf-c that corresponds
to the generated code you are using!

# TODO items

Currently, these are in a file called
[TODO](https://github.com/protobuf-c/protobuf-c/blob/master/TODO) in
the source package.
