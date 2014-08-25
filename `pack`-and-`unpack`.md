## Reference

Modules defined here implement Python's `struct` like wrappers. To use more imperative and generally more powerful approach, use `BinaryReader` or `BinaryWriter` instead ([[Writer and Reader]]), as format strings are not great solution for compilcated types and so on. They are still OK for smaller reads & writes though.

All functions take optional (wrapped in `[` and `]`) `ByteOrder byteOrder` template parameter which defaults to `ByteOrder.Native`.
Calling function with modified `ByteOrder` parameter changes default byte order which lasts until one of `<>@=` is found.

### `binary.pack`

Pack functions have two overloads, one returning encoded data and taking values to encode as parameters, and second taking `std.stdio.File` as first argument and values to encode following first argument.

  - `ubyte[] pack(string format, [ByteOrder byteOrder = ByteOrder.Native])(T... params)`

    Packs specified parameters according to `format`. Passing inconvertible parameter and type specifier,
    results in static assert failure. All packed data is returned as `ubyte[]`.

  - `void pack(string format, [ByteOrder byteOrder = ByteOrder.Native])(File file, T... params)`
    
    Works exactly like previous one, with difference that all packed data is written to `file`.

  - `ubyte[] pack([ByteOrder byteOrder = ByteOrder.Native])(T... params)`
    
    Works like first `pack` overload but format string is inffered by `binary.format.formatOf` template.
    If could not infer format string from parameters, static assert fails.

  - `void pack([ByteOrder byteOrder = ByteOrder.Native])(File file, T... params)`
    
    Works like above but output data is written to `file`.

### `binary.unpack`

Similar to `pack` functions described above unpacking functions have two overloads, one taking InputRange of `ubyte`s and second taking `std.stdio.File`.

  - `void unpackTo(string format, [ByteOrder byteOrder = ByteOrder.Native])([ref] Range range, ref T... params)` <br/>
    `void unpackTo(string format, [ByteOrder byteOrder = ByteOrder.Native])(File range, ref T... params)`
   
    Unpacks data from `range` or `file` into `params`. All parameters must be valid references. Range is taken by reference whenever possible (`auto ref`), which means passed array of bytes is modified. To prevent that, pass `yourarray.save` as first parameter.

    __NOTE__: Specified `Range` must be a valid input range of `ubyte` element type.

    ```d
    ubyte a; int b;
    file.unpackTo(a, b)
    ```

  - `void unpackTo([ByteOrder byteOrder = ByteOrder.Native])([ref] Range range, ref T... params)` <br/>
    `void unpackTo([ByteOrder byteOrder = ByteOrder.Native])(File range, ref T... params)`

     In this overload format string is inferred from argument types with `binary.format.formatOf` template.
    
  - `auto unpack(string format, [ByteOrder byteOrder = ByteOrder.Native])([ref] Range range)` <br/>
    `auto unpack(string format, [ByteOrder byteOrder = ByteOrder.Native])(File file)`
    
    Works exactly like previous ones, except that all data is returned as tuple. 
    In this overload `format` is __required__.

  - `unpacker(string format)(auto ref Range range)` <br/>
    `unpacker(string format)(File range)` <br/>
    
    Returns instance of `Unpacker` struct which is an InputRange. Useful when there's repeating binary encoded data.
    
    ```D
    ubyte[] bytes = pack!`<hshs`(1, "one", 2, "two");
    auto unpacker = unpacker!`<hs`(bytes);
   
    foreach(num, str; unpacker)
    {
        writeln(num, " ", str); // Prints 1 one\n 2 two
    }
    ```