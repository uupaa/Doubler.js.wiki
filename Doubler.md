# Doubler.js

Doubler.js は SQLite に指定可能な UTF16 の文字列を生成します。

Base64 を SQLite に設定する場合に比べて、より効率的にストレージを利用できます。

## Mobile Browser unavailable UTF16 words:

| Browser             | unavailable UTF16 words   |
|---------------------|---------------------------|
| MobileSafari        | NULL, BOM                 |
| Chrome for Android  | NULL, BOM, SurrogatePairs |
| Android Browser     | NULL                      |
| Mac Safari          | NULL, BOM                 |
| Mac Chrome          | NULL, BOM, SurrogatePairs |

## Doubler code point

| source       | Doubler.encode   | note           |
|--------------|------------------|----------------|
| [0x00, 0x00] | [0x0020, 0x8000] | null           |
| [0x00, 0x01] | [0x0001]         |                |
|    :         |                  |                |
| [0x00, 0x1f] | [0x001f]         |                |
| [0x00, 0x20] | [0x0020, 0x8020] | escape 0x20    |
| [0x00, 0x21] | [0x0021]         |                |
|    :         |                  |                |
| [0xd7, 0xff] | [0xd7ff]         |                |
| [0xd8, 0x00] | [0x0020, 0x5800] | SurrogatePairs |
|    :         |                  |                |
| [0xdf, 0xff] | [0x0020, 0x5fff] | SurrogatePairs |
| [0xe0, 0x00] | [0xe000]         |                |
|    :         |                  |                |
| [0xff, 0xfd] | [0xfffd]         |                |
| [0xff, 0xfe] | [0x0020, 0x7ffe] | BOM            |
| [0xff, 0xff] | [0x0020, 0x7fff] | BOM            |
|--------------|------------------|----------------|
| [0x00] end   | [0x0020, 0x9000] | tail byte      |
|   :          |                  |                |
| [0xff] end   | [0x0020, 0x90ff] | tail byte      |


<a name="Doubler.encode">
## Doubler.encode

Doubler.encode(source:Uint8ByteArray):Uint16DoublerPackedDataArray は、ByteArray を Doubler にエンコードします。


<a name="Doubler.decode">
## Doubler.decode

Doubler.decode(source:Uint16DoublerPackedDataArray):Uint8ByteArray は、Doubler を ByteArray にデコードします。


