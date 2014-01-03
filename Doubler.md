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

Doubler.encode は ByteArray(0x00〜0xff で構成された数値の配列) を受け取り、WordArray(0x0000〜0xffff で構成された数値の配列)を返します。

Doubler.encode は、 0x0040 (@ アットマーク) をエスケープコードとして使用しています。

```js
+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+
| source                        | Doubler.encode   | Doubler.decode | encode logic              | decode logic                      |
+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+
| [0x00, 0x00] (NULL)           | [0x0040, 0x8000] | [0x00, 0x00]   | 0x0000 + 0x8000 = 0x8000  | 0x8000 - 0x8000 = [0x00, 0x00]    |
| [0x00, 0x40] (EscapeCode `@`) | [0x0040, 0x8040] | [0x00, 0x40]   | 0x0040 + 0x8000 = 0x8040  | 0x8040 - 0x8000 = [0x00, 0x40]    |
| [0xd8, 0x00] (SurrogatePairs) | [0x0040, 0x5800] | [0xd8, 0x00]   | 0xd800 - 0x8000 = 0x5800  | 0x5800 + 0x8000 = [0xd8, 0x00]    |
|    :                          |    :             |    :           |                           |                                   |
| [0xdf, 0xff] (SurrogatePairs) | [0x0040, 0x5fff] | [0xdf, 0xff]   | 0xdfff - 0x8000 = 0x5fff  | 0x5fff + 0x8000 = [0xdf, 0xff]    |
| [0xff, 0xfe] (BOM)            | [0x0040, 0x7ffe] | [0xff, 0xfe]   | 0xfffe - 0x8000 = 0x7ffe  | 0x7ffe + 0x8000 = [0xff, 0xfe]    |
| [0xff, 0xff] (BOM)            | [0x0040, 0x7fff] | [0xff, 0xff]   | 0xffff - 0x8000 = 0x7fff  | 0x7fff + 0x8000 = [0xff, 0xff]    |
+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+
| [0x00, 0x01]                  | [0x0001]         |                | through                   | through                           |
|    :                          |    :             |                |                           |                                   |
| [0x00, 0x3f]                  | [0x003f]         |                |                           |                                   |
| [0x00, 0x41]                  | [0x0041]         |                |                           |                                   |
|    :                          |    :             |                |                           |                                   |
| [0xd7, 0xff]                  | [0xd7ff]         |                |                           |                                   |
| [0xe0, 0x00]                  | [0xe000]         |                |                           |                                   |
|    :                          |    :             |                |                           |                                   |
| [0xff, 0xfd]                  | [0xfffd]         |                |                           |                                   |
+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+

+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+
| source (tail byte)            | Doubler.encode   | Doubler.decode | encode logic              | decode logic                      |
+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+
| [0x00]                        | [0x0040, 0x9000] | [0x00]         | 0x0000 + 0x9000 = 0x9000  | 0x9000 - 0x9000 = [0x00]          |
|    :                          |    :             |    :           |                           |                                   |
| [0xff]                        | [0x0040, 0x90ff] | [0xff]         | 0x00ff + 0x9000 = 0x90ff  | 0x90ff - 0x9000 = [0xff]          |
+-------------------------------+------------------+----------------+---------------------------+-----------------------------------+

```

<a name="Doubler.encode">
## Doubler.encode

Doubler.encode(source:Uint8ByteArray):Uint16DoublerPackedDataArray は、ByteArray を Doubler にエンコードします。


<a name="Doubler.decode">
## Doubler.decode

Doubler.decode(source:Uint16DoublerPackedDataArray):Uint8ByteArray は、Doubler を ByteArray にデコードします。


