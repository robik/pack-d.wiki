## Format reference

Most Pack-D functions use format strings to define types of arguments. Although D is a typed language and
you may wonder why they are necessary, they are not. All types will be inferred, but format string casts arguments to specified types saving you all casts.

Format strings used in general are very similar to [format strings used by Python's `struct` module](http://docs.python.org/2/library/struct.html#format-strings).

### Available modifier characters

Modifier characters change byte order in place.
  
  Character   | Effect
  ------------|--------------------
  `=`         | Use native endian byte order
  `<`         | Use little endian byte order
  `>`         | Use big endian byte order
  `@`         | Use network byte order(big endian)
  
__Example__: `pack!"<i>i"(500, 500)` encodes first number in little endian and second in big endian.

### Available type specifiers
  
  Character  | Type       | Size  
  -----------|------------|----------
  `c`        | `char`     | 1
  `b`        | `byte`     | 1
  `B`        | `ubyte`    | 1
  `h`        | `short`    | 2 
  `H`        | `ushort`   | 2
  `i`        | `int`      | 4
  `I`        | `uint`     | 4
  `p`        | `ptrdiff_t`| 4/8
  `P`        | `size_t`   | 4/8
  `l`        | `long`     | 8
  `L`        | `ulong`    | 8
  `f`        | `float`    | 4
  `d`        | `double`   | 8
  `s`        | `string`   | string length + nul
  `S`        | `string`   | string length
  `x`        | -          | 1 (null/skip byte)


> __TIP__: Common rule for (almost) all type specifiers is that all lowercase letters represent signed types and
uppercase letters represent unsigned types.

Types with size `4/8` (`p` and `P`) depend on local machine architecture. On 32 bit architectures they occupy 4 bytes, on 64 bit architectures they occupy 8 bytes.

Additionaly all type specifiers can be preceded by number of occurences.
For example, `pack!"cc"('a', 'b')` is equivalent to `pack!"2c"('a', 'b')`.
Note that behaviour is different with strings: if type specifier is preceded by
a number and parameter is an array, `n` characters are packed.
For example: `pack!"5c"("Hello World")` will pack only first 5 characters.

When number appears in `unpack` format string, returned type is an static array. For example, type of `unpack!"6h"` is `short[6]`.

Character `x` have slighty different meaning depending if used in `pack` or `unpack` functions. When passed to `pack`, null byte is added to output. When passed to `unpack`, one byte is skipped from input data.

__Examples__:

 - `2h`  2 signed shorts (native endian)
 - `<2I` 2 insigned integers (little endian)
 - `i4xL` signed integer, 4 null bytes and unsigned long
 - `Sx` or `s` null terminated string

Next: [[`pack` and `unpack` functions]]