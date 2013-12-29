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

| source   | Doubler.encode   | code point     |
|----------|------------------|----------------|
| [0x0000] | [0x0020, 0x8000] | null           |
| [0x0001] | [0x0001]         |                |
|    :     |                  |                |
| [0x001f] | [0x001f]         |                |
| [0x0020] | [0x0020, 0x8020] | escape 0x20    |
| [0x0021] | [0x0021]         |                |
|    :     |                  |                |
| [0xd7ff] | [0xd7ff]         |                |
| [0xd800] | [0x0020, 0x5800] | SurrogatePairs |
|    :     |                  |                |
| [0xdfff] | [0x0020, 0x5fff] | SurrogatePairs |
| [0xe000] | [0xe000]         |                |
|    :     |                  |                |
| [0xfffd] | [0xfffd]         |                |
| [0xfffe] | [0x0020, 0x7ffe] | BOM            |
| [0xffff] | [0x0020, 0x7fff] | BOM            |

### tail byte

| source | Doubler.encode   |
|--------|------------------|
| [0x00] | [0x0020, 0x9000] |
|   :    |                  |
| [0xff] | [0x0020, 0x90ff] |


<a name="Doubler.encode">
## Doubler.encode

Doubler.encode(source:Uint8ByteArray):Uint16DoublerPackedDataArray は、ByteArray を Doubler にエンコードします。


<a name="Doubler.decode">
## Doubler.decode

Doubler.decode(source:Uint16DoublerPackedDataArray):Uint8ByteArray は、Doubler を ByteArray にデコードします。


