**HSF** files contain model data for characters, items, and boards. They include vertex data, textures, and likely a hierarchy.

**Contents**
* [Header](https://github.com/Sage-of-Mirrors/HoneyBee/wiki/HSF#header)
  * [Magic Number](https://github.com/Sage-of-Mirrors/HoneyBee/wiki/HSF#magic-number)
  * [Offsets](https://github.com/Sage-of-Mirrors/HoneyBee/wiki/HSF#offsets)

# Header

HSF files begin with a header that is 176/0xB0 long. It contains the magic number for the HSF format and a set of offsets and counts for the data in the file.

## Magic Number

The magic number for HSF files is `HSF` followed by a version string. In Mario Party 5, this is `V037`. Therefore, the complete magic for Mario Party 5 HSF files is `HSFV037`. Note that the magic has one byte of padding (a zero) to pad it to 8 bytes.

| Offset |  Length  |   Name   | Value |
|--------|----------|----------|-------|
|  0x00  |     3    | Magic    | "HSF" |
|  0x03  |     4    | Version  | "V037" (Mario Party 5) |
|  0x07  |     1    | Padding  | 0     |

## Offsets

| Offset |  Data  |
|--------|--------|
|  0x00  |   A    |
|  0x08  |   A    |
|  0x10  |   A    |
|  0x18  |   A    |
|  0x20  |   Position data    |
|  0x28  |   Color 0 Data    |
|  0x30  |   Tex Coord 0 data    |
|  0x38  |   Primitive data    |
|  0x40  |   A    |
|  0x48  |   A    |
|  0x50  |   A    |
|  0x58  |   A    |
|  0x60  |   A    |
|  0x68  |   A    |
|  0x70  |   A    |
|  0x78  |   A    |
|  0x80  |   A    |
|  0x88  |   A    |
|  0x90  |   A    |
|  0x98  |   A    |
|  0xA0  |   String table    |