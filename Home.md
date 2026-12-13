# 紹介

IO_HEIF は、HEIF (HEIC) のバイナリを解釈・編集する PHP ライブラリです。
`IO_HEIF` は [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF) の `IO_ISOBMFF` を継承したクラスで、box の解釈・書き出し・ダンプは IO_ISOBMFF が行います ([IO_ISOBMFF の Wiki](https://github.com/yoya/IO_ISOBMFF/wiki))。
IO_HEIF が足すのは HEVC (H.265) との変換で、HEVC のバイトストリームから 1 枚の HEIC を作る `fromHEVC()` と、HEIC の item を HEVC のバイトストリームで取り出す `toHEVC()` があります。

HEVC の解釈に [IO_HEVC](https://github.com/yoya/IO_HEVC)、ビット単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit)、ICC プロファイルの表示に [IO_ICC](https://github.com/yoya/IO_ICC) を使っています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_heif
```

PHP 5.4 以降と、IO_Bit (`~3.0 || ^4.0`)、IO_ISOBMFF (`~2.6 || ^4.0`)、IO_HEVC (`~1.5 || ^2.0`)、IO_ICC (`^1.1.3 || ^2.0`) が必要です。
composer を使わないときは、それぞれを clone して include_path に並べます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_ICC.git
% git clone https://github.com/yoya/IO_ISOBMFF.git
% git clone https://github.com/yoya/IO_HEVC.git
% git clone https://github.com/yoya/IO_HEIF.git
% php -d include_path=.:IO_Bit:IO_ICC:IO_ISOBMFF:IO_HEVC:IO_HEIF IO_HEIF/sample/heiftree.php -f input.heic
```

## できること

- HEVC → HEIC: HEVC のバイトストリーム (Annex B 形式) の最初の IDR ピクチャから、1 枚の画像の HEIC を作る
- HEIC → HEVC: item ID か役割 (主画像、サムネイル、補助画像) で選んだ item を、HEVC のバイトストリームで取り出す
- IO_ISOBMFF から受け継ぐもの: box の木のダンプ、property と item の一覧、box の削除、ICC プロファイルの追加、書き出し

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_HEIF/wiki/Design) | IO_ISOBMFF との継承関係、fromHEVC が作る box、toHEVC の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_HEIF/wiki/Usage) | HEVC と HEIC の変換、継承したメソッドのコード例 |
| [機能](https://github.com/yoya/IO_HEIF/wiki/API) | IO_HEIF が足したメソッドの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_HEIF/wiki/Samples) | `sample/` のスクリプトの使い方と出力例 |
| [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) | HEIF の構造の解説 (入門から実務まで。item・property・参照・ブランドの全一覧、特別な値、実装による違い、脆弱性、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki) | box の解釈を IO_ISOBMFF から継承する (依存) |
| [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki) | 画像データ (HEVC) の解釈に使う (依存) |
| [IO_ICC](https://github.com/yoya/IO_ICC/wiki) | colr の ICC プロファイルを読む (IO_ISOBMFF を通した依存) |
| [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki) | 同じ HEIF の仕組みで AV1 を使う画像形式 |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_Exif](https://github.com/yoya/IO_Exif/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

IO_ISOBMFF・IO_HEVC・IO_Bit・IO_ICC は vendor/ (composer install) か include_path から読みます (例: `php -d include_path=.:../IO_Bit:../IO_ICC:../IO_ISOBMFF:../IO_HEVC tests/run.php`)。
失敗すると終了コード 1 を返します。
