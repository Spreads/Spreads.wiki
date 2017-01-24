Basic principles
------------------

* We know the type we are serializing - it is always some `T`.
* However, this type could be the `Variant` type, including recursive `Variant` (one that contains `Variants` as its subtype).
* Primitive (blittable) types are serialized as is (native layout) without any headers, so that `int32` takes just 4 bytes. These type do not support versioning. Custom primitive types must apply a special attribute to opt-in to this behavior, otherwise they are treated as object types.
* All non-primitive types are serialized *as if they are wrapped in `Variant` type*.
* Variant header has version, flags, type code, type size and subtype code:
  
  ```
  Variant header
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
  +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
  |  Ver  | Flg |C|    TypeCode   |  TypeSize     | SubTypeCode   |
  +---------------------------------------------------------------+
  ```

  - Type code below *64* is for known primitive types. For them version is always zero, TypeSize is either zero or a positive size that is checked against known size, SubTypeCode is zero.
  - For non-primitive types `TypeSize` is either zero or the size of SubType for containers (arrays, recursive Variants).
  - Version zero for non-primitive types always means JSON UTF8 payload (excluding arrays of primitive types, which are compressed with Blosc by default).
  - `C` flag set to true with version zero means `lz4` compression as implemented in Blosc library. For arrays of fixed-sized types byte/bit shuffle is applied (the compression format is saved inside Blosc header, so we only need 1-bit flag). Non-zero versions could have other compression methods.

* After the header, all non-primitive type have `Int32` length, which excludes the header and itself. The total message length is `8 bytes + payload length` for non-primitive types, and `4 bytes + TypeSize` for primitive types.

  ```
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
  +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
  |                       Variant header                          |
  +---------------------------------------------------------------+
  |R|                     Payload length                          |
  +---------------------------------------------------------------+
  ```
* Versioning only applies to payload, all the above must hold for any version.
* Spreads library only has default implementations with zero version, optionally compressed (e.g. with some heuristics such as uncompressed size above some limit). There is a mechanism to plug custom converters. For writing, a converter with the highest version is used. For reading the version is defined by the header.



_______________________________________________________________________


**Everything below this line is outdated and will be updated after the basic principles from above are implemented**


This is work-in-progress Spreads serialization specification.

Goals:
* Optimize for hot paths, simplify for other paths;
* Pluggable flexible implementations for custom types;
* Support format versioning (e.g. switching from default BSON to custom implementation then to another one and still being able to work with old data without converting).

Primitive types
-----------------
Primitive types are CLR-primitive types plus blittable structs with `SerializationAttribute` and property `BlittableSize` that must be equal to the calculated size (we consider a type `T` blittable when an array `T[2]` could be pinned in memory). We use **opt-in** strategy and require the attribute even if a struct is blittable.

Primitive types should **never** change their binary representation. For a new struct, the attribute should be used with care only if there is a 100% conviction that the struct will never change. Otherwise, use the default BSON fallback or a custom IBinaryConverter<T> interface implementation.

Primitive types are the fastest to serialize. We use some undocumented C# features (`__makeref`/`__refvalue` keywords) to make generic serialization of primitive types as fast as direct concrete serialization, e.g. of `int`. Also, arrays of primitive types are laid out contiguously in memory, and we could apply byte shuffling and blazingly fast LZ4 compression to reduce storage size by 4x<sup>[1](#footnote1)</sup> or more without loosing speed<sup>[2](#footnote2)</sup>.



IBinaryConverter<T>
-----------------
If a type is not primitive as defined above, we check if it implements IBinaryConverter<T> or if there is a registered instance of such an interface.

```
 public interface IBinaryConverter<T> {
        /// <summary>
        /// Equivalent to check Size > 0
        /// </summary>
        bool IsFixedSize { get; }

        /// <summary>
        /// Zero for variable-length types, positive value for fixed-size types.
        /// </summary>
        int Size { get; }

        /// <summary>
        /// Version of the converter.
        /// </summary>
        int Version { get; }

        /// <summary>
        /// Returns the size of serialized bytes including the version+lenght header.
        /// For types with non-fixed size this method could serialize value into the memoryStream if it is not 
        /// possible to calculate serialized bytes length without actually performing serialization.
        /// </summary>
        int SizeOf(T value, out MemoryStream memoryStream);

        /// <summary>
        /// For types with non-fixed size this method assumes that the pointer has enough capacity.
        /// Use SizeOf method to determine the bytes size of the value before writing. If SizeOf
        /// sets memoryStream then write its content directly, otherwise ToPtr will do the same serialization job twice.
        /// </summary>
        int ToPtr(T value, IntPtr ptr, MemoryStream memoryStream = null);

        /// <summary>
        /// Reads new value or fill existing value with data from the pointer, 
        /// returns number of bytes read including any header.
        /// If not IsFixedSize, checks that version from the pointer equals the Version property.
        /// </summary>
        int FromPtr(IntPtr ptr, ref T value);
    }
```


Header
-------------------
All non-primitive types have a 8-byte header.
```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |R|                Length (including header)                    |
    +---------------+---------------+-------------------------------+
    |  Fmt Version  |     Flags   |C|           Reserved            |
    +---------------+---------------+-------------------------------+
    |                     Serialized Payload                      ...

Flags
* C - is compressed
* ...TBD

```

Arrays
------------
Arrays of primitive types have a single header and values are stored contiguously. By default, we compress arrays of primitive types using Blosc library and set compressed flag `C`. There is no special treatment of arrays of non-primitive types. An array `T[]` is treated as a type `U` and one could register a `IBinaryConverter<U>` custom implementation if needed.

TODO: If a type implements IBinaryConverter<T> and IsFixedSize = true, we manually write each element using the interface implementation, and then compress (same layout as for arrays of primitive types).

TODO: If `IBinaryConverter<T>` is defined for `T`, we cannot ignore it for `T[]`, probably we should add length prefix and write values consequently. Falling back to BSON when a user has defined a custom conversion is counter intuitive. We could create an abstract class that implements `IBinaryConverter<T[]>` as virtual methods.

Nested types (WIP)
------------
It is possible (and quite easy with JSON.NET) to apply our special serialization logic to nested types, e.g. to arrays of primitive types defined in a POCO:

```
public class NestedPrimitive
{
     public int MyInt {get; set;}
     public long[] MyPrimitiveArray {get; set;}
}
```
However, we do not do so and won't try. We had such logic in the very first implementation of a binary serializer, and never actually used that feature. It adds a lot of complexity. If one really needs a special treatment of nested members, then she or he should implement `IBinaryConverter<NestedPrimitive>` and manually apply our serializer to the members.


Format versioning (WIP)
---------------
We support format versioning , where format stands for BSON, JSON, FlatBuffers, SBE, etc. - that is not data members, but the way the data is converted to binary. For example, one could decide that default BSON is not efficient and to migrate to FlatBuffers. To do so, one should implement `IBinaryConverter<T>` interface as a standalone class or make the type `T` implement that interface.


Base converter classes (WIP)
----------------------------
TBD special methods or base classes that allow to switch easily to protobufs-net, separate examples how to use FlatBuffers with nested types.


Endianness
----------
Only little-endian is supported.

________________________________________________

_Footnotes:_

<a name="footnote1">1</a>: 4x compression is typical for numeric data such as stock prices. It will be less for random data and much more for regular data;

<a name="footnote2">2</a>: See description and benchmarks of the [Blosc](https://github.com/Blosc/c-blosc) library.