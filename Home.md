Doubler は Uint8Array(0x00 - 0xFF) から数値を2個づつ取り出し、Uint16Array(0x0000 - 0xFFFF) にパックします。
パック後の値は、UTF16セーフな値になります。

## API

```js
var Doubler = {
    "encode":   Doubler_encode, // Doubler.encode(source:Uint8Array):Uint16Array
    "decode":   Doubler_decode  // Doubler.decode(source:Uint16Array):Uint8Array
};
```


## Benchmark

ブラウザで画像をWebSQL(SQLite)にキャッシュするケースでは、Base64 に比べて2〜2.5倍のデータを保存可能になり、デコードは2〜5倍速になります。

### Chrome 39

| Codec   | Encode | Decode | Data Size |  エンコード後のサイズ  |
|---------|--------|--------|-----------|------------------------|
| Base64  | 0 ms   | 2 ms   | 100 KB    |  133% (増える)         |
| Doubler | 3 ms   | 2 ms   | 100 KB    |  51%  (半分に)         |
| Base64  | 7 ms   | 18 ms  | 1 MB      |  133% (増える)         |
| Doubler | 7 ms   | 6  ms  | 1 MB      |  51%  (半分に)         |
| Base64  | 27 ms  | 78 ms  | 5 MB      |  133% (増える)         |
| Doubler | 19 ms  | 14 ms  | 5 MB      |  51%  (半分に)         |

### Node.js 0.10.33

参考までに Node.js でのスコアはこちらになります。  
Node.js には global.atob と global.btoa が存在しないため、Codec.Base64.encode と Codec.Base64.decode を使用しています。

| Codec   | Encode | Decode | Data Size |  エンコード後のサイズ  |
|---------|--------|--------|-----------|------------------------|
| Base64  | 10 ms  | 22 ms  | 100 KB    |  133% (増える)         |
| Doubler | 1 ms   | 0 ms   | 100 KB    |  51%  (半分に)         |
| Base64  | 96 ms  | 221 ms | 1 MB      |  133% (増える)         |
| Doubler | 13 ms  | 3  ms  | 1 MB      |  51%  (半分に)         |
| Base64  | 296 ms | 742 ms | 5 MB      |  133% (増える)         |
| Doubler | 65 ms  | 13 ms  | 5 MB      |  51%  (半分に)         |

## Doubler Spec.

### Mobile Browser unavailable UTF16 words:

SQLite に保存できない文字を調査したところ以下のようになっていました。  
Doubler ではこれらを全て回避するように符号化を行います。

| Browser             | Unavailable UTF16 words   |
|---------------------|---------------------------|
| Mobile Safari       | NULL, BOM                 |
| Chrome for Android  | NULL, BOM, SurrogatePairs |
| Android Browser     | NULL                      |
| Mac Safari          | NULL, BOM                 |
| Mac Chrome          | NULL, BOM, SurrogatePairs |

## Doubler code point

Doubler の符号化テーブルです。

Doubler.encode は Uint8Array(0x00〜0xff で構成された数値の配列) を受け取り、Uint16Array(0x0000〜0xffff で構成された数値の配列)を返します。

Doubler.encode は 0x0040 (@ アットマーク) をエスケープコードとして使用しています。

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
