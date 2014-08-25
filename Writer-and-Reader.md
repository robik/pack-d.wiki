## Writer and Reader

### `binary.writer.BinaryWriter` 

`BinaryWriter` provides easy way to build binary data with more object oriented approach. It is used internally by packing and unpacking functions described in previous chapter. However it does not use format strings. It is an valid `OutputRange`. 

__Example__

```d
BinaryWriter writer = BinaryWriter(ByteOrder.LittleEndian);
writer.write(15UL);
writer.write!byte('a');
writeln(writer.position); // ulong.sizeof + byte.sizeof = 9
writeln(writer.buffer); // [15, 0, 0, 0,  0, 0, 0, 0,  97]

writer.byteOrder = ByteOrder.BigEndian;
writer.write!ushort(5);
writeln(writer.buffer); // [15, 0, 0, 0,  0, 0, 0, 0,  97, 0, 5]
writer.clear(); // buffer is now empty
```

__Methods__

##### `void write(T)(T data)`
##### `void put(T)(T data)`

Writes `data` of specified type to internal `buffer`. 

> __Since 0.3__
> 
> If `data` is an array data is written as is, without null terminator nor length indicator. To write null
> terminated arrays (such as strings) use `writeString` instead. To write arrays with their length use 
> `writeArray` instead.

> __Before 0.3__
>
> If `T` is a string, null terminator is appended, for any other array type `data` is written as is.


##### `void writeArray(T)(T[] arr)`

_Added in 0.3_

Writes `arr` to `buffer`. First it writes array length down-casted to `uint` which makes it possible to read on 32 bit architectures. Then it writes array elements. If array length is bigger than `uint.max` you'll be informed by subtle `Exception`.

##### `void writeString(T)(T[] str)`

_Added in 0.3_

Works like `write` for arrays with appending null terminator at the end.

##### `ubyte[] buffer`

Buffer with built binary data.

##### `size_t position() @property`

Current position in buffer.