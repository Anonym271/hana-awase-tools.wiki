# Hana Awase Package Format
Integers are stored as *Big Endians*.
### Header
The header only consists of a pointer to the content table (big endian!).
```
int32 kvsOffset;
```
### KVS (Content Table)
The content table is stored as a [AMF](https://en.wikipedia.org/wiki/Action_Message_Format) dictionary at offset `kvsOffset`.
```
seek(kvsOffset);
AMFSerializedObject kvs;
```
The deserialized object will be a dictionary mapping file names to (offset, length) tuples:
```
key: string (file name)
item: [
   offset: int (file offset in the package file)
   length: int (length of the file in bytes)
]
```
### Files
Each file's data begins at the offset defined in `kvs` and has the corresponding (compressed) length. The files are compressed using the DEFLATE algorithm, without any headers.