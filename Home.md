## What is pack-d

Pack-d is a library written in [D Programming Language](http://dlang.org) for making reading and writing binary data easier. It is heavily inspired by Python's [`struct`](https://docs.python.org/3.3/library/struct.html) module.

D standard library module `std.bitmanip` indeed allows to convert single values to binary data and vice-versa but does not provide any Reader/Writer primitives leaving to you reading (size of type) bytes manually. Although it is doable, it quickly bloats your code. Here Pack-d comes to help. It takes care of reading bytes from file or memory and automatically converts it among other things which will be described later.

 - [[Installation]]
 - [[Format Reference]]
 - [[`pack` and `unpack` functions]]
 - [[Writer and Reader]]