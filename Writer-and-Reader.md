 - [BinaryWriter](#BinaryWriter)
   - [put](#write)
   - [write](#write)
   - [writeString](#writeString)
   - [writeArray](#writeArray)
   - [fill](#fill)
   - [padFill](#padFill)
   - [clear](#clear)
   - [buffer](#buffer)
   - [position](#position)


## BinaryWriter

`BinaryWriter` (defined in `binary.writer`) provides easy way to build binary data with more object oriented approach. It is used internally by packing and unpacking functions described in previous chapter. However it does not use format strings. It is an valid `OutputRange`. 

### Example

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

### Methods

##### <a name="write"></a> `void write(T)(T data)`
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


##### <a name="writeArray"></a>`void writeArray(T)(T[] arr)`

_Added in 0.3_

Writes `arr` to `buffer`. First it writes array length down-casted to `uint` which makes it possible to read on 32 bit architectures. Then it writes array elements. If array length is bigger than `uint.max` you'll be informed by subtle `Exception`.

##### <a name="writeString"></a>`void writeString(T)(T[] str)`

_Added in 0.3_

Works like `write` for arrays with appending null terminator at the end.

##### <a name="fill"></a>`void fill(size_t times, ubyte value = 0)`

Writes `value` `times` times.

##### <a name="padFill"></a>`void padFill(size_t offset, ubyte value = 0)`

Writes `value` until position is `offset`. Allows to fill buffer with values up to specified offset.
If offset is lower than current value, nothing happens.

##### <a name="clear"></a>`void clear()`

Clears internal buffer and resets position to 0.

### Fields

##### <a name="buffer"></a>`ubyte[] buffer`

Buffer with built binary data.

### Properties

##### <a name="position"></a>`size_t position()`

Gets or sets current position in buffer.