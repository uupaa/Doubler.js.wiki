# Doubler.js


## Mobile Browser unavailable UTF16 words:

| Browser             | unavailable UTF16 words   |
|---------------------|---------------------------|
| MobileSafari        | NULL, BOM                 |
| Chrome for Android  | NULL, BOM, SurrogatePairs |
| Android Browser     | NULL                      |
| Mac Safari          | NULL, BOM                 |
| Mac Chrome          | NULL, BOM, SurrogatePairs |

## Doubler code point and escape characters

 |-------------------------|----------------|---------------------------|
 | source (Uint8 word)     | Doubler.encode | Doubler.decode            |
 |-------------------------|----------------|---------------------------|
 | 0x0000 (null)           | 0x0020, 0x8000 | 0x8000 - 0x8000 -> 0x0000 |
 |-------------------------|----------------|---------------------------|
 | 0x0001                  | 0x0001         |                           |
 |    |                    |    |           |                           |
 | 0x001f                  | 0x001f         |                           |
 |-------------------------|----------------|---------------------------|
 | 0x0020 (escape 0x20)    | 0x0020, 0x8020 | 0x8020 - 0x8000 -> 0x0020 |
 |-------------------------|----------------|---------------------------|
 | 0x0021                  | 0x0021         |                           |
 |    |                    |    |           |                           |
 | 0xd7ff                  | 0xd7ff         |                           |
 |-------------------------|----------------|---------------------------|
 | 0xd800 (SurrogatePairs) | 0x0020, 0x5800 | 0x5800 | 0x8000 -> 0xd800 |
 |    |                    |    |           |    |                      |
 | 0xdfff                  | 0x0020, 0x5fff | 0x5fff | 0x8000 -> 0xdfff |
 |-------------------------|----------------|---------------------------|
 | 0xe000                  | 0xe000         |                           |
 |    |                    |    |           |                           |
 | 0xfffd                  | 0xfffd         |                           |
 |-------------------------|----------------|---------------------------|
 | 0xfffe (BOM)            | 0x0020, 0x7ffe | 0x7ffe | 0x8000 -> 0xfffe |
 | 0xffff (BOM)            | 0x0020, 0x7fff | 0x7fff | 0x8000 -> 0x7fff |
 |-------------------------|----------------|---------------------------|

### tail byte
 |-------------------------|----------------|---------------------------|
 | source (Uint8)          | Doubler.encode | Doubler.decode            |
 |-------------------------|----------------|---------------------------|
 | 0x00 (tail byte)        | 0x0020, 0x9000 | 0x9000 - 0x9000 -> 0x00   |
 |   |                     |    |           |    |                      |
 | 0xff                    | 0x0020, 0x90ff | 0x9000 - 0x90ff -> 0xff   |
 |-------------------------|----------------|---------------------------|


<a name="Doubler.encode">
## Doubler.encode

Doubler.encode(source:Uint8ByteArray):Uint16DoublerPackedDataArray は、ByteArray を Doubler にエンコードします。


<a name="Doubler.decode">
## Doubler.decode

Doubler.decode(source:Uint16DoublerPackedDataArray):Uint8ByteArray は、Doubler を ByteArray にデコードします。


