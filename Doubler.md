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

Doubler.encode は、 0x0020 (スペース文字) をエスケープコードとして使用しています。

```js
+-------------------------+----------------+---------------------------+
| source                  | Doubler.encode | Doubler.decode            |
+-------------------------+----------------+---------------------------+
| 0x00, 0x00 (null)       | 0x0020, 0x8000 | 0x8000 - 0x8000 -> 0x0000 |
+-------------------------+----------------+---------------------------+
| 0x00, 0x01              | 0x0001         |                           |
|    |                    |    |           |                           |
| 0x00, 0x1f              | 0x001f         |                           |
+-------------------------+----------------+---------------------------+
| 0x00, 0x20 (escape code)| 0x0020, 0x8020 | 0x8020 - 0x8000 -> 0x0020 |
+-------------------------+----------------+---------------------------+
| 0x00, 0x21              | 0x0021         |                           |
|    |                    |    |           |                           |
| 0xd7, 0xff              | 0xd7ff         |                           |
+-------------------------+----------------+---------------------------+
| 0xd8, 0x00 (Surrogate)  | 0x0020, 0x5800 | 0x5800 + 0x8000 -> 0xd800 |
|    |                    |    |           |    |                      |
| 0xdf, 0xff              | 0x0020, 0x5fff | 0x5fff + 0x8000 -> 0xdfff |
+-------------------------+----------------+---------------------------+
| 0xe0, 0x00              | 0xe000         |                           |
|    |                    |    |           |                           |
| 0xff, 0xfd              | 0xfffd         |                           |
+-------------------------+----------------+---------------------------+
| 0xff, 0xfe (BOM)        | 0x0020, 0x7ffe | 0x7ffe + 0x8000 -> 0xfffe |
| 0xff, 0xff (BOM)        | 0x0020, 0x7fff | 0x7fff + 0x8000 -> 0x7fff |
+-------------------------+----------------+---------------------------+

+-------------------------+----------------+---------------------------+
| source (tail byte)      | Doubler.encode | Doubler.decode            |
+-------------------------+----------------+---------------------------+
| 0x00                    | 0x0020, 0x9000 | 0x9000 - 0x9000 -> 0x00   |
|   |                     |    |           |    |                      |
| 0xff                    | 0x0020, 0x90ff | 0x9000 - 0x90ff -> 0xff   |
+-------------------------+----------------+---------------------------+
```

<a name="Doubler.encode">
## Doubler.encode

Doubler.encode(source:Uint8ByteArray):Uint16DoublerPackedDataArray は、ByteArray を Doubler にエンコードします。


<a name="Doubler.decode">
## Doubler.decode

Doubler.decode(source:Uint16DoublerPackedDataArray):Uint8ByteArray は、Doubler を ByteArray にデコードします。


