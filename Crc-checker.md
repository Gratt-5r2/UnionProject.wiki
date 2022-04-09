# class `CCRC32` and `CCRC64`
Properties:\
`string FileName` - file name.\
`uint_t Length` - file or memory length.\
`uint_t Crc32 or Crc64` - crc code.

Methods:\
`CCRC32 or CRC64( HMODULE module )` - creates crc hash of the module.\
`CCRC32 or CRC64( string fileName )` - creates crc hash of the file.\
`CCRC32 or CRC64( byte* buffer, uint length )` - creates crc hash of the memory.

# Example
in:
```cpp
CCRC32 crc( "Gothic2.exe" );
cmd <<
  "File name: " << crc.FileName << endl <<
  "File size: " << crc.Length << endl <<
  "File hash: " << string( crc.Crc32, 16 ) << endl;
```
out:
```
File name: Gothic2.exe
File size: 9038140
File hash: D32D21
```