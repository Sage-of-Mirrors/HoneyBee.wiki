Some **BIN** files are simple archives containing other files. They consist of a header followed by the data for each file. There is no directory structure, and files do not have names or any other identifiers.

# Header

The header consists of two parts: the number of files contained in the archive, and the offset of each file within it. The offset is relative to the start of the archive.

| Offset|       Length       |    Name    |
|-------|--------------------|------------|
|  0x00 |   4                | File count |
|  0x04 |   4 * File count   | File Data Offsets |

# File Data

File data consists of three parts: the length of the file data, a bitfield representing flags, and the file data proper.

When a file is compressed, the length field describes the length of the file data when it is uncompressed.

| Offset |       Length       |    Name     |
|--------|--------------------|-------------|
|  0x00  |   4                | File length |
|  0x04  |   4                | Flag bitfield |
|  0x08  |   Variable         | File data   |

## Flags

The flags appear to signal when a file is compressed, along with what compression algorithm it uses. The bits are described below, in big endian order (lo to hi).

| Bit | Description |
|-----|-------------|
|  0  | When only this bit is set, the file is compressed with Hudson Soft's Type 1 RLE compression. |
|  1  | When set with bits 0 and 2, the file is compressed with ZLIB compression. |
|  2  | When set with bits 0 and 1, the file is compressed with ZLIB compression. |
|  3  | ? |