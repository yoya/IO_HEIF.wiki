[[Home]] > [[HEIF 形式|Format]]

# HEIF 形式

HEIF (HEIC) の画像ファイルがどう組み立てられているかを、段階を追って説明します。
HEIF は ISOBMFF の上に作られた形式で、box の作りと meta の中の item の仕組み (iloc, iinf, iref など) は [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) にあります。
このページは、その上で HEIF が決めていること (item の性質、HEVC のデータの入れ方、サムネイルや透過、グリッド) を扱います。
IO_HEIF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | HEIC の写真を使ったことがある人 | HEIF とは何か、item と property の全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ブランド、HEVC のデータの入れ方、実際のバイト列、ダンプ |
| 3. 詳細 | パーサを書く・直す人 | iprp / ipco / ipma、主な property、hvcC、参照の種類、グリッド、item・property・参照・entity group・ブランドの全一覧、auxC の URN、NAL ユニットの種類、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 表示までの手順、版や拡張、落とし穴、安全、実装による違い、有名な脆弱性、道具、うんちく |

例に使うファイルは次の 3 つです。

| ファイル | 作り方 | 中身 |
|---|---|---|
| `fromhevc.heic` (1178 バイト) | ffmpeg (libx265) で作った 64x64 の HEVC を `heiffromhevc.php` で変換 | 画像 1 枚 |
| `libheif.heic` (1284 バイト) | 透過のある 128x128 の PNG を `heif-enc -t 32` (libheif 1.23.7) で変換 | 主画像、透過、サムネイル、サムネイルの透過 |
| `grid.heic` (663 バイト) | 128x64 の PNG を `heif-enc --cut-tiles 64` で変換 | 64x64 のタイル 2 枚を並べたグリッド |

# レベル 1: 入門

## HEIF とは

HEIF (High Efficiency Image File Format) は、ISO/IEC 23008-12 (MPEG-H Part 12) で決められた画像のファイル形式です。
ISOBMFF の入れ物に、符号化した画像と、その大きさや色などの情報を入れます。HEVC (H.265) で符号化した HEIF を、拡張子から HEIC と呼びます。
Apple が iOS 11 (2017 年) から iPhone の写真の標準の形式にして、広く使われるようになりました。

1 つのファイルに、次のようなものをまとめて入れられます。

- 主画像と、そのサムネイル
- 透過 (アルファ) や深度などの補助画像
- 大きな画像をタイルに分けたもの (グリッド)
- Exif や XMP のメタデータ
- 連写や動く写真のような画像の列 (画像シーケンス)

AVIF は同じ仕組みで AV1 の画像を入れたものです ([AVIF 形式](https://github.com/yoya/IO_AVIF/wiki/Format))。

## item と property

HEIF のファイルの中身は、meta の中の目録で表します。

- item: 画像 1 枚や Exif のような、データのまとまりです。番号 (item ID) と種類 (`hvc1` など) を持ちます。
- property: item の性質 (幅と高さ、色、HEVC の設定など) です。ipco に一列に並べ、ipma で「どの item にどの property が付くか」を表します。同じ property を複数の item で共有できます。
- 参照: iref で item どうしを結びます (「item 3 は item 1 のサムネイル」など)。

![libheif.heic の item と property](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-items.svg)

# レベル 2: 基礎

## ブランドで見分ける

ftyp のブランドで、HEIF かどうかと中の符号化の種類が分かります ([ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の ftyp)。

| ブランド | 意味 | MIME タイプ |
|---|---|---|
| `mif1` | HEIF の画像 (符号化は問わない) | `image/heif` |
| `msf1` | HEIF の画像シーケンス | `image/heif-sequence` |
| `heic` | HEVC の Main か Main Still Picture プロファイルの画像 | `image/heic` |
| `heix` | HEVC の Main 10 か RExt (Format Range Extensions) プロファイルの画像 | `image/heic` |
| `hevc` `hevx` | HEVC の画像シーケンス (それぞれ heic、heix と同じプロファイル) | `image/heic-sequence` |
| `miaf` | MIAF (ISO/IEC 23000-22) の制約に従う | |

`libheif.heic` の ftyp は `heic` で、互換ブランドは `mif1` `heic` `miaf` です。

## HEVC のデータは長さ付きで入れる

HEVC の映像は NAL ユニットという単位の列です。ふつうの HEVC のファイル (`.hevc`、Annex B 形式) は、NAL ユニットの前に開始コード `00 00 00 01` を置いて区切ります。

```
00000000: 0000 0001 4001 0c01 ffff 0160 0000 0300  ....@......`....
```

HEIF では、開始コードの代わりに NAL ユニットの長さ (ふつう 4 バイト) を前に置いて、mdat に入れます。
また、VPS・SPS・PPS (復号の設定) は mdat ではなく、property の hvcC に入れます。`fromhevc.heic` の先頭はこうなっています。

```
00000000: 0000 0018 6674 7970 6865 6963 0000 0000  ....ftypheic....
00000010: 6d69 6631 6865 6963 0000 032d 6d64 6174  mif1heic...-mdat
00000020: 0000 0321 2801 af13 808b c773 f195 dcbf  ...!(......s....
```

- 0 バイト目から 24 バイトの ftyp、24 バイト目から 813 バイトの mdat です。このファイルは mdat が meta より前にあります。
- 32 バイト目の `00 00 03 21` (801) が NAL ユニットの長さで、続く `28 01` が NAL ユニットのヘッダです。`0x28` の 2〜7 ビット目 (`010100` = 20) が NAL の種類で、IDR_N_LP (キーフレームのスライス) です。

IO_HEIF の `fromHEVC()` と `toHEVC()` は、この 2 つの形を行き来します ([[設計|Design]] の「fromHEVC が作る box」「toHEVC の流れ」)。

## IO_HEIF で見る

`sample/heiftree.php` は、property の一覧と item ごとの役割を出します ([[サンプル一覧|Samples]])。

```
% php sample/heiftree.php -f libheif.heic
Props:
[1]: hvcC profile:3(Main Still Picture profile) level:30 chroma:1(YUV420)
(略)
[2]: colr subtype:nclx
[3]: ispe width:128 height:128
[4]: pixi channels:8,8,8
[5]: hvcC profile:4(Format range extentions) level:30 chroma:0(Grayscale)
(略)
[6]: pixi channels:8
[7]: auxC auxtype:urn:mpeg:hevc:2015:auxid:1
[8]: hvcC profile:3(Main Still Picture profile) level:30 chroma:1(YUV420)
(略)
[9]: ispe width:64 height:64
[10]: clap
[11]: hvcC profile:4(Format range extentions) level:30 chroma:0(Grayscale)
(略)
Items:
[1]: pitm type:hvc1 ref:0 offset:1029 length:108
(略)
    [1]hvcC:3,30,1 [2?]colr:nclx [3?]ispe:128,128 [4?]pixi:8,8,8 
[2]: auxl:1 type:hvc1 ref:0 offset:1137 length:63
(略)
    [5]hvcC:4,30,0 [3?]ispe:128,128 [6?]pixi:8 [7]auxC 
[3]: thmb:1 type:hvc1 ref:0 offset:1200 length:51
(略)
    [8]hvcC:3,30,1 [2?]colr:nclx [9?]ispe:64,64 [4?]pixi:8,8,8 [10]clap 
[4]: auxl:3 type:hvc1 ref:0 offset:1251 length:33
(略)
    [11]hvcC:4,30,0 [9?]ispe:64,64 [6?]pixi:8 [7]auxC [10]clap 
Warning:
```

- item 1 が主画像 (`pitm`)、item 2 がその透過 (`auxl:1`)、item 3 がサムネイル (`thmb:1`)、item 4 がサムネイルの透過 (`auxl:3`) です。
- 透過の item は、グレースケール (chroma 0) の HEVC の画像に、透過を表す auxC が付いたものです。
- `[2?]` の `?` は、essential (レベル 3) でない property です。

# レベル 3: 詳細

## iprp / ipco / ipma

iprp は、ipco と ipma を入れるコンテナです (FullBox ではない)。

- ipco: property の box をただ並べたものです (FullBox ではない)。並んだ順に 1 から番号が付きます。
- ipma (FullBox): item ごとに、付ける property の番号の列を持ちます。

| 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|
| 4 | entry_count | `entryCount` |
| 2 (version 0) / 4 (version 1) | item_ID | `entryArray` の `itemID` |
| 1 | association_count | `associationCount` |
| 1 (flags のビット 0 が 0) / 2 (1) | essential (1 ビット) と property_index (7 / 15 ビット) | `associationArray` の `essential`, `propertyIndex` |

![ipma の 1 つの結びつきのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-ipma.svg)

- property_index は 1 から数えます。0 は「property なし」の意味です。
- essential が 1 の property は、読む側がそれを理解できなければ、その item を扱ってはいけません。libheif は HEVC の設定 (hvcC) や透過の印 (auxC) を essential にしています。

`libheif.heic` の ipma の始まりは次のとおりです。

```
00000399: 0000 002e 6970 6d61 0000 0000 0000 0004  ....ipma........
000003a9: 0001 0481 0203 0400 0204 8503 0687 0003  ................
```

entry_count 4、item 1 に 4 つ: `81` (essential 1、番号 1)、`02`、`03`、`04`。次の item 2 に 4 つ: `85` (essential 1、番号 5)、`03`、`06`、`87` (essential 1、番号 7) です。

## 主な property

| type | 内容 | 種類 | IO_ISOBMFF のキー |
|---|---|---|---|
| `hvcC` | HEVC の設定と VPS・SPS・PPS (下の表) | 設定 | `profileIdc` など、`nalArrays` |
| `ispe` | 幅と高さ (各 4 バイト)。FullBox | 説明 | `width`, `height` |
| `pixi` | チャンネルの数と、それぞれのビット数。FullBox | 説明 | `channelCount`, `channelArray` |
| `colr` | 色の情報。`nclx` (色域・変換特性・行列の番号)、`prof` / `rICC` (ICC プロファイル) | 説明 | `subtype`, `data` |
| `pasp` | 画素の縦横比 (hSpacing, vSpacing) | 説明 | `hspace`, `vspace` |
| `auxC` | 補助画像の種類 (URN) と追加の情報。FullBox | 説明 | `auxType`, `auxSubType` |
| `clap` | 切り取り (幅、高さ、中心のずれを分数で) | 変換 | `width_N`, `width_D`, `height_N`, ... |
| `irot` | 回転 (下位 2 ビット × 90 度、反時計回り) | 変換 | `angle` |
| `imir` | 反転 (ビット 0 で軸を選ぶ) | 変換 | (読まない) |

変換 (transformative) の property は、復号した画像に ipma に並んだ順で適用します。それ以外は、画像を説明するだけです。

colr の nclx は 2 バイトずつの colour_primaries、transfer_characteristics、matrix_coefficients と、1 ビットの full_range_flag (残り 7 ビットは reserved) です。

```
00000198: 0000 0013 636f 6c72 6e63 6c78 0001 000d  ....colrnclx....
000001a8: 0006 80                                  ...
```

`libheif.heic` では、1 (BT.709)、13 (sRGB)、6 (BT.601)、フルレンジ です。IO_ISOBMFF は nclx の中身を `data` のバイト列のまま持ちます。

`libheif.heic` のサムネイルは、64x64 で符号化して clap で 32x32 に切り取っています (`heif-info` は `thumbnail: 32x32` と出します)。

```
00000301: 0000 0028 636c 6170 0000 0020 0000 0001  ...(clap... ....
00000311: 0000 0020 0000 0001 ffff ffe0 0000 0002  ... ............
00000321: ffff ffe0 0000 0002                      ........
```

幅 32/1、高さ 32/1、中心のずれ −32/2 = −16 (横と縦) です。中心のずれは、切り取る範囲の中心の、元の画像の中心からの位置です。

## hvcC (HEVC の設定)

hvcC は ISO/IEC 14496-15 の HEVCDecoderConfigurationRecord です (FullBox ではない)。先頭の 23 バイトの後に、NAL ユニットの配列が続きます。

![hvcC の先頭 23 バイト](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-hvcc.svg)

| 位置 | ビット | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 0 | 8 | configurationVersion (1) | `version` |
| 1 | 2, 1, 5 | general_profile_space, general_tier_flag, general_profile_idc | `profileSpace`, `tierFlag`, `profileIdc` |
| 2 | 32 | general_profile_compatibility_flags | `profileCompatibilityFlags` |
| 6 | 48 | general_constraint_indicator_flags | `constraintIndicatorFlags` |
| 12 | 8 | general_level_idc (30 倍した値。30 はレベル 1) | `levelIdc` |
| 13 | 4, 12 | reserved (`1111`), min_spatial_segmentation_idc | `minSpatialSegmentationIdc` |
| 15 | 6, 2 | reserved (`111111`), parallelismType | `parallelismType` |
| 16 | 6, 2 | reserved, chromaFormat (0: モノクロ、1: 4:2:0、2: 4:2:2、3: 4:4:4) | `chromaFormat` |
| 17 | 5, 3 | reserved, bitDepthLumaMinus8 | `bitDepthLumaMinus8` |
| 18 | 5, 3 | reserved, bitDepthChromaMinus8 | `bitDepthChromaMinus8` |
| 19 | 16 | avgFrameRate | `avgFrameRate` |
| 21 | 2, 3, 1, 2 | constantFrameRate, numTemporalLayers, temporalIdNested, lengthSizeMinusOne | 同じ名前 |
| 22 | 8 | numOfArrays | `numOfArrays` |

NAL ユニットの配列は、それぞれ次の形です (キーは `nalArrays` の要素)。

| ビット | 内容 | IO_ISOBMFF のキー |
|---|---|---|
| 1, 1, 6 | array_completeness, reserved (0), NAL_unit_type (32: VPS, 33: SPS, 34: PPS, 39: SEI) | `array_completeness`, `reserved`, `NALUnitType` |
| 16 | numNalus | `numNalus` |
| 16 + n | nalUnitLength と NAL ユニット (numNalus 回) | `nalus` (`nalUnitLength`, `nalUnit`) |

lengthSizeMinusOne + 1 が、mdat の NAL ユニットの前に置く長さのバイト数です (3 なら 4 バイト)。

## 参照の種類 (iref)

iref の子の box の type が参照の種類です。from と to の向きは種類ごとに決まっています ([ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の iref)。

| type | from の item | to の item |
|---|---|---|
| `thmb` | サムネイル | 元の画像 |
| `auxl` | 補助画像 (透過、深度など) | 元の画像 |
| `cdsc` | メタデータ (Exif、XMP) | 説明する画像 |
| `dimg` | 派生画像 (グリッドなど) | 材料の画像 (並べる順) |

`libheif.heic` の iref は、`auxl` (2 → 1)、`auxl` (4 → 3)、`thmb` (3 → 1) です。

補助画像の種類は auxC の URN で表します。HEVC の HEIF では、透過が `urn:mpeg:hevc:2015:auxid:1`、深度が `urn:mpeg:hevc:2015:auxid:2` です。AVIF などは `urn:mpeg:mpegB:cicp:systems:auxiliary:alpha` を使います。

## item の種類

| itemType | 内容 |
|---|---|
| `hvc1` | HEVC で符号化した画像 |
| `grid` | 派生画像: 材料の画像をタイルとして並べる |
| `iovl` | 派生画像: 材料の画像を重ねる |
| `iden` | 派生画像: 材料の画像に変換の property だけを適用する |
| `Exif` | Exif のデータ (先頭 4 バイトが TIFF ヘッダまでのずれ、その後に Exif) |
| `mime` | MIME タイプで表すデータ (XMP なら `application/rdf+xml`) |

## グリッド

`grid` の item のデータは、ふつう idat に入れます (iloc の construction_method が 1)。`grid.heic` の idat は次の 8 バイトです。

```
00000049: 0000 0010 6964 6174 0000 0001 0080 0040  ....idat.......@
```

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 1 | version (0) |
| 1 | 1 | flags (ビット 0 が 1 なら、出力の幅と高さが 4 バイト) |
| 2 | 1 | rows_minus_one (行の数 − 1) |
| 3 | 1 | columns_minus_one (列の数 − 1) |
| 4 | 2 か 4 | output_width |
| 6 か 8 | 2 か 4 | output_height |

`grid.heic` は 1 行 2 列、出力は 128x64 です。タイルの item 2 と 3 は、iref の `dimg` (1 → 2, 3) で左上から行ごとの順に並べます。タイルの infe は flags のビット 0 (隠し item) が 1 です。

```
% php sample/heiftree.php -f grid.heic
(略)
Items:
[1]: pitm type:grid method:1 ref:0 offset:0 length:8
    (idat) version:0 flags:0 rows-1:0 cols-1:1 width:128 height:64
    [1?]ispe:128,64 [5]pixi:8,8,8 [3?]colr:nclx 
[2]: dimg:1 type:hvc1 method:0 ref:0 offset:539 length:62
(略)
```

## 種類の名前の空間

HEIF のファイルには、4 文字の名前で種類を表す場所がいくつもあります。どれも MP4RA (MPEG-4 の登録機関) の登録簿に載っています。
ここの表は [MP4RA の登録簿のデータ](https://github.com/mp4ra/mp4ra.github.io/tree/main/CSV) (2026 年 11 月 20 日の版) から、HEIF の画像に関わるものを全部取り出したものです。
「内容」は登録簿の英語の説明を訳したもので、「規格」は登録簿の欄です (HEIF は ISO/IEC 23008-12、14496-12 は ISOBMFF、MIAF は ISO/IEC 23000-22)。

| 置き場所 | 名前の空間 | 数 |
|---|---|---|
| infe の item_type | item の種類 | 27 |
| ipco の子の box の type | property の種類 | 85 |
| iref の子の box の type | 参照の種類 | 19 |
| grpl の子の box の type | entity group の種類 | 29 |
| ftyp のブランド | 画像の規格のブランド | 45 |
| auxC の aux_type | 補助画像の種類 (URN) | 下の表 |

### item の種類 (item_type) の全一覧

種類は 3 つに分かれます。符号化の item はデータを復号器に渡す画像、派生の item は他の画像 (`dimg` の参照先) から作る画像、メタデータの item は画像ではないデータです。

| itemType | 内容 | 種類 | 規格 |
|---|---|---|---|
| `auvd` | 補助の映像の記述 | メタデータ | 14496-12 |
| `av01` | AV1 の画像 | 符号化 | AVIF |
| `avc1` | AVC (H.264) の画像 | 符号化 | HEIF |
| `Exif` | Exif | メタデータ | HEIF |
| `evc1` | EVC の画像 | 符号化 | HEIF |
| `grid` | グリッド (タイルを並べる) | 派生 | HEIF |
| `hvc1` | HEVC の画像 | 符号化 | HEIF |
| `hvt1` | HEVC のタイルの画像 | 符号化 | HEIF |
| `iden` | 恒等 (変換の property だけを適用) | 派生 | HEIF |
| `iovl` | オーバーレイ (重ねる) | 派生 | HEIF |
| `j2k1` | JPEG 2000 の符号列 | 符号化 | 15444-16 |
| `jpeg` | JPEG の画像 | 符号化 | HEIF |
| `jxs1` | JPEG XS の画像 | 符号化 | JPEG XS |
| `lhv1` | 階層 HEVC の画像 | 符号化 | HEIF |
| `mint` | データの完全性 | メタデータ | HEIF |
| `mime` | MIME タイプで表すデータ (XMP など) | メタデータ | 14496-12 |
| `mski` | マスク | 符号化 | HEIF |
| `rgan` | 領域 | メタデータ | HEIF |
| `vvc1` | VVC の画像 | 符号化 | HEIF |
| `unci` | 非圧縮の画像 | 符号化 | 23001-17 |
| `it35` | ITU-T T.35 のデータ | メタデータ | 14496-12 |
| `nnr1` | ニューラルネットワークの表現 (NNR) | 符号化 | 14496-15 |
| `auxi` | 補助情報 (暗号化) | メタデータ | CENC (23001-7) |
| `jai0` | JPEG AI の画像 | 符号化 | JPEG AI |
| `sato` | サンプル変換 (画素ごとの演算) | 派生 | AVIF |
| `tmap` | トーンマップ (HDR のゲインマップ) | 派生 | HEIF |
| `cfen` | 色の形式の拡張 | 派生 | HEIF |

![multi.heic の item と参照](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-item-graph.svg)

IO_ISOBMFF は infe の item_type を `itemType` として読むだけで、種類ごとの扱いの違いはありません。`tree()` が中身まで出すのは `grid` (idat の ImageGrid) だけです。IO_HEIF が HEVC として取り出せるのは、hvcC を持つ item (ふつうは `hvc1`) です。

### property の全一覧

「IO_ISOBMFF」の列の「解釈」は値を読んでキーに入れるもの、「生のまま」は box の中身を読まずに元のバイト列を写すものです。

| type | 内容 | 規格 | IO_ISOBMFF |
|---|---|---|---|
| `aebr` | 自動露出ブラケットの情報 | HEIF | 生のまま |
| `afbr` | フラッシュ露出の情報 | HEIF | 生のまま |
| `altt` | 読み上げ用の説明文 | HEIF | 生のまま |
| `amve` | 視聴環境の明るさ | HEIF | 生のまま |
| `auxC` | 補助画像の種類 (URN) | HEIF | 解釈 |
| `av1C` | AV1 の設定 | AVIF | 解釈 |
| `avcC` | AVC の設定 | HEIF | 生のまま |
| `brnd` | item のブランド | 14496-12 | 生のまま |
| `cclv` | 内容の色の範囲 | HEIF | 生のまま |
| `clap` | 切り取り | HEIF | 解釈 |
| `clli` | 内容の明るさの最大と平均 | HEIF | 生のまま |
| `crtt` | 作成時刻 | HEIF | 生のまま |
| `colr` | 色の情報 (nclx、ICC) | HEIF | 解釈 |
| `covi` | 覆う範囲 (全天球) | OMAF (23090-2) | 生のまま |
| `dobr` | 被写界深度の情報 | HEIF | 生のまま |
| `evcC` | EVC の設定 | HEIF | 生のまま |
| `fade` | 切り替え効果: フェード | HEIF | 生のまま |
| `fobr` | 焦点の情報 | HEIF | 生のまま |
| `fovi` | 魚眼の必須の情報 | OMAF (23090-2) | 生のまま |
| `fvsi` | 魚眼の補足の情報 | OMAF (23090-2) | 生のまま |
| `hvcC` | HEVC の設定 | HEIF | 解釈 |
| `iaux` | item の補助情報 (暗号化) | CENC (23001-7) | 生のまま |
| `ienc` | item の暗号化 | CENC (23001-7) | 生のまま |
| `iivo` | 最初の視線の向き | OMAF (23090-2) | 生のまま |
| `imir` | 反転 | HEIF | 生のまま |
| `irot` | 回転 | HEIF | 解釈 |
| `iscl` | 拡大縮小 | HEIF | 生のまま |
| `ispe` | 幅と高さ | HEIF | 解釈 |
| `jpgC` | JPEG の設定 | HEIF | 生のまま |
| `jxsH` | JPEG XS のヘッダ | JPEG XS | 生のまま |
| `lhvC` | 階層 HEVC の設定 | HEIF | 生のまま |
| `lsel` | 階層の選択 | HEIF | 生のまま |
| `mcrs` | 3D モデルの座標系 | OGC 24-038 | 生のまま |
| `mdcv` | マスタリングの表示装置の色 | HEIF | 生のまま |
| `mdft` | 更新時刻 | HEIF | 生のまま |
| `mskC` | マスクの設定 | HEIF | 生のまま |
| `mtxf` | 3D モデルの変換 | OGC 24-038 | 生のまま |
| `oinf` | HEVC の動作点 | HEIF | 生のまま |
| `ovly` | オーバーレイの設定 | OMAF (23090-2) | 生のまま |
| `pano` | パノラマの情報 | HEIF | 生のまま |
| `pasp` | 画素の縦横比 | HEIF | 解釈 |
| `pixi` | チャンネルとビット数 | HEIF | 解釈 |
| `prfr` | 投影の形式 | OMAF (23090-2) | 生のまま |
| `rloc` | 相対位置 | HEIF | 生のまま |
| `rotn` | 回転 (全天球) | OMAF (23090-2) | 生のまま |
| `rref` | 必要な参照の種類 | HEIF | 生のまま |
| `rwpk` | 領域ごとの詰め込み | OMAF (23090-2) | 生のまま |
| `splt` | 切り替え効果: 分割 | HEIF | 生のまま |
| `ssld` | スライドショーの表示時間の目安 | HEIF | 生のまま |
| `stpe` | 切り替え時間の目安 | HEIF | 生のまま |
| `stvi` | フレームパッキング (立体) | OMAF (23090-2) | 生のまま |
| `subs` | サブサンプルの情報 | HEIF | 生のまま |
| `tiep` | 3D モデルの対応点 | OGC 24-038 | 生のまま |
| `tols` | 階層 HEVC の出力レイヤ | HEIF | 生のまま |
| `udes` | 利用者の説明 (題名、タグなど) | HEIF | 生のまま |
| `v3cC` | V3C の設定 | V3C (23090-10) | 生のまま |
| `v3tp` | V3C のアトラスのタイル | V3C (23090-10) | 生のまま |
| `vssn` | 視聴空間 | OMAF (23090-2) | 生のまま |
| `vutp` | V3C のユニットのヘッダ | V3C (23090-10) | 生のまま |
| `vvcC` | VVC の設定 | HEIF | 生のまま |
| `wbbr` | ホワイトバランスの情報 | HEIF | 生のまま |
| `wipe` | 切り替え効果: ワイプ | HEIF | 生のまま |
| `zoom` | 切り替え効果: ズーム | HEIF | 生のまま |
| `hdlp` | handler の対応 (item とメディア) | 14496-12 | 生のまま |
| `cmpd` | 成分の定義 | 23001-17 | 生のまま |
| `uncC` | 非圧縮の画像の設定 | 23001-17 | 生のまま |
| `cpal` | 成分のパレット | 23001-17 | 生のまま |
| `cpat` | 成分の配列パターン (Bayer など) | 23001-17 | 生のまま |
| `clev` | 成分の基準レベル | 23001-17 | 生のまま |
| `splz` | 偏光のパターン | 23001-17 | 生のまま |
| `snuc` | センサーのむらの補正 | 23001-17 | 生のまま |
| `sbpm` | センサーの欠陥画素の表 | 23001-17 | 生のまま |
| `cloc` | 色差の位置 | 23001-17 | 生のまま |
| `fpac` | フレームパッキングの情報 | 23001-17 | 生のまま |
| `disi` | 視差の情報 | 23001-17 | 生のまま |
| `ilcp` | インターレースのフィールド | 23001-17 | 生のまま |
| `nnrC` | NNR の設定 | 14496-15 | 生のまま |
| `taic` | TAI 時計の情報 | 23001-17 | 生のまま |
| `itai` | item の TAI 時刻 | 23001-17 | 生のまま |
| `jaih` | JPEG AI のヘッダ | JPEG AI | 生のまま |
| `cexg` | 制約付きのグリッドの範囲 | HEIF | 生のまま |
| `dadj` | 視差の調整 | HEIF | 生のまま |
| `stag` | 立体の aggressor (MP4RA の名前は Stereo aggressors) | HEIF | 生のまま |
| `reve` | 基準の視聴環境 | HEIF | 生のまま |
| `ndwt` | 標準の白の明るさ | HEIF | 生のまま |

### 参照の種類 (iref) の全一覧

「IO_ISOBMFF」の列の「解釈」は、from の item ID と to の item ID の列を読むものです。`iloc` の参照は、iref の version によらず 16 ビットの ID として読みます。

| type | 名前 | 規格 | IO_ISOBMFF |
|---|---|---|---|
| `auxl` | 補助画像 | HEIF | 解釈 |
| `base` | 事前派生の元 | HEIF | 生のまま |
| `cdsc` | 内容の説明 | HEIF | 解釈 |
| `dimg` | 派生画像の材料 | HEIF | 解釈 |
| `dpnd` | 符号化の依存 | HEIF | 生のまま |
| `eroi` | 領域 | HEIF | 生のまま |
| `evir` | EVC のスライス | HEIF | 生のまま |
| `exbl` | スケーラブル | HEIF | 生のまま |
| `fdel` | ファイル配送 | 14496-12 | 生のまま |
| `font` | フォント | 14496-12 | 生のまま |
| `iloc` | データの位置 | 14496-12 | 解釈 (16 ビットの ID のみ) |
| `mask` | 領域のマスク | HEIF | 生のまま |
| `mint` | データの完全性 | HEIF | 生のまま |
| `pred` | 予測符号化 | HEIF | 生のまま |
| `prem` | 乗算済みの透過 | MIAF | 生のまま |
| `tbas` | HEVC のタイルのベース | HEIF | 生のまま |
| `thmb` | サムネイル | HEIF | 解釈 |
| `auxr` | 補助情報 | CENC (23001-7) | 生のまま |
| `rpds` | 領域分割のグループ | HEIF | 生のまま |

`prem` は向きに注意が要ります。libheif は、色の画像から透過の画像へ `prem` を張り、色の画像が透過で乗算済みであることを表します (libheif 1.23.7 の context.cc)。`auxl` とは from と to が逆です。

### entity group の全一覧

entity group は、meta の中の `grpl` の子の box で、item や track の組を表します (連写やブラケット撮影など)。IO_ISOBMFF は grpl を読まず、元のバイト列を写します。

| grouping_type | 内容 | 規格 |
|---|---|---|
| `acgl` | 共通の性質を持つ VVC のサブピクチャの track | 14496-15 |
| `aebr` | 自動露出のブラケット撮影 | HEIF |
| `afbr` | フラッシュ露出のブラケット撮影 | HEIF |
| `albc` | アルバム | HEIF |
| `amgl` | 性質の異なる VVC のサブピクチャの track | 14496-15 |
| `altr` | どれか 1 つを選ぶ代替 | 14496-12 |
| `brst` | 連写 | HEIF |
| `dobr` | 被写界深度のブラケット撮影 | HEIF |
| `eply` | 再生の組 (V3C) | V3C (23090-10) |
| `eqiv` | 同じ内容 | HEIF |
| `favc` | お気に入り | HEIF |
| `fobr` | 焦点のブラケット撮影 | HEIF |
| `iaug` | 音声付きの画像 | HEIF |
| `opeg` | VVC の動作点 | 14496-15 |
| `oval` | 切り替えて使うオーバーレイ | OMAF (23090-2) |
| `ovbg` | 一緒に見せるオーバーレイと背景 | OMAF (23090-2) |
| `pano` | パノラマ | HEIF |
| `slid` | スライドショー | HEIF |
| `ster` | 立体 (左右の組) | HEIF |
| `swpc` | 物体の切り替え (V3C) | V3C (23090-10) |
| `swtk` | 切り替えられる VVC の track | 14496-15 |
| `tsyn` | 同時に撮影したもの | HEIF |
| `vipo` | 視点 | OMAF (23090-2) |
| `vvcb` | VVC のビットストリーム | 14496-15 |
| `wbbr` | ホワイトバランスのブラケット撮影 | HEIF |
| `prsl` | プリセレクション | 14496-12 |
| `stem` | 立体と、片目用の代わり | HEIF |
| `pymd` | 画像のピラミッド (縮小の段) | HEIF |
| `rgpa` | 領域分割 | HEIF |

### 画像のブランドの全一覧

HEIF、MIAF、AVIF と、HEIF の上に作られた JPEG 2000、JPEG XS、JPEG AI の規格のブランドです。

| ブランド | 意味 | 規格 |
|---|---|---|
| `1pic` | 1 枚のイントラ符号化の画像 | HEIF |
| `avci` | AVC の画像 | HEIF |
| `avcs` | AVC の画像シーケンス | HEIF |
| `avif` | AV1 の画像 | AVIF |
| `avio` | AV1 のイントラだけ | AVIF |
| `avis` | AV1 の画像シーケンス | AVIF |
| `evbi` | EVC Baseline の画像 | HEIF |
| `evbs` | EVC Baseline の画像シーケンス | HEIF |
| `evmi` | EVC Main の画像 | HEIF |
| `evms` | EVC Main の画像シーケンス | HEIF |
| `heic` | HEVC の画像 | HEIF |
| `heim` | L-HEVC の画像 | HEIF |
| `heis` | L-HEVC の画像 | HEIF |
| `heix` | HEVC の画像 (10 ビットなど) | HEIF |
| `hevc` | HEVC の画像シーケンス | HEIF |
| `hevm` | L-HEVC の画像シーケンス | HEIF |
| `hevs` | L-HEVC の画像シーケンス | HEIF |
| `hevx` | HEVC の画像シーケンス (10 ビットなど) | HEIF |
| `j2ki` | JPEG 2000 の画像 | 15444-16 |
| `j2ks` | Motion JPEG 2000 | 15444-16 |
| `j2is` | JPEG 2000 の画像シーケンス | 15444-16 |
| `jpeg` | JPEG の画像 | HEIF |
| `jpgs` | JPEG の画像シーケンス | HEIF |
| `jxsi` | JPEG XS の画像 | JPEG XS |
| `jxss` | JPEG XS の画像シーケンス | JPEG XS |
| `MA1B` | AVIF Baseline | AVIF |
| `MA1A` | AVIF Advanced | AVIF |
| `MiAB` | MIAF AVC Basic | MIAF |
| `MiAC` | MIAF 透過の動画 (fragment) | MIAF |
| `miaf` | MIAF の共通の要件 | MIAF |
| `MiAn` | MIAF アニメーション | MIAF |
| `MiBu` | MIAF 連写 | MIAF |
| `MiCm` | MIAF CMAF 互換 | MIAF |
| `mif1` | HEIF の画像の構造 | HEIF |
| `mif2` | HEIF の画像の構造 (CICP の透過と深度) | HEIF |
| `MiHA` | MIAF HEVC Advanced | MIAF |
| `MiHB` | MIAF HEVC Basic | MIAF |
| `MiHE` | MIAF HEVC Extended | MIAF |
| `MiPr` | MIAF 段階的な復号と表示 | MIAF |
| `msf1` | HEIF の画像シーケンスの構造 | HEIF |
| `pred` | 予測で符号化した画像 item | HEIF |
| `vvic` | VVC の画像 | HEIF |
| `vvis` | VVC の画像シーケンス | HEIF |
| `jaii` | JPEG AI の画像 | JPEG AI |
| `tmap` | トーンマップの派生画像がある | HEIF |

### auxC の補助画像の種類

auxC の aux_type は、NUL で終わる URN の文字列です。libheif 1.23.7 が透過と深度として扱うものは次のとおりです。

| aux_type | 意味 | 使うところ |
|---|---|---|
| `urn:mpeg:hevc:2015:auxid:1` | 透過 | HEVC の HEIF |
| `urn:mpeg:avc:2015:auxid:1` | 透過 | AVC の HEIF |
| `urn:mpeg:mpegB:cicp:systems:auxiliary:alpha` | 透過 | 符号化によらない (AVIF など、`mif2` のブランド) |
| `urn:mpeg:hevc:2015:auxid:2` | 深度 | HEVC の HEIF |
| `urn:mpeg:mpegB:cicp:systems:auxiliary:depth` | 深度 | 符号化によらない |

`multi.heic` の透過の auxC は次の 39 バイトで、version と flags (0) の後が URN と NUL です。aux_subtype は無く、IO_ISOBMFF の `auxSubType` は空になります。

```
00000313: 0000 0027 6175 7843 0000 0000 7572 6e3a  ...'auxC....urn:
00000323: 6d70 6567 3a68 6576 633a 3230 3135 3a61  mpeg:hevc:2015:a
00000333: 7578 6964 3a31 00                        uxid:1.
```

### HEVC の NAL ユニットの種類

HEVC の NAL ユニットのヘッダは 2 バイトで、最初のバイトの 2〜7 ビット目 (`(byte >> 1) & 0x3f`) が nal_unit_type です。名前は FFmpeg の libavcodec/hevc/hevc.h の列挙に合わせています。

| 値 | 名前 | 内容 |
|---|---|---|
| 0, 1 | TRAIL_N, TRAIL_R | ふつうのスライス |
| 2, 3 | TSA_N, TSA_R | 時間方向のレイヤの切り替え点 |
| 4, 5 | STSA_N, STSA_R | 段階的な時間方向のレイヤの切り替え点 |
| 6, 7 | RADL_N, RADL_R | 復号できる先行ピクチャ |
| 8, 9 | RASL_N, RASL_R | 読み飛ばす先行ピクチャ |
| 10〜15 | RSV_VCL_N10〜R15 | 予約 (VCL) |
| 16, 17, 18 | BLA_W_LP, BLA_W_RADL, BLA_N_LP | ストリームのつなぎ目のキーフレーム |
| 19, 20 | IDR_W_RADL, IDR_N_LP | IDR (キーフレーム) |
| 21 | CRA_NUT | 途中から再生できるキーフレーム |
| 22, 23 | RSV_IRAP_VCL22, 23 | 予約 (キーフレーム) |
| 24〜31 | RSV_VCL24〜31 | 予約 (VCL) |
| 32 | VPS_NUT | ビデオパラメータセット |
| 33 | SPS_NUT | シーケンスパラメータセット |
| 34 | PPS_NUT | ピクチャパラメータセット |
| 35 | AUD_NUT | アクセスユニットの区切り |
| 36, 37 | EOS_NUT, EOB_NUT | シーケンスの終わり、ストリームの終わり |
| 38 | FD_NUT | 詰め物 |
| 39, 40 | PREFIX_SEI, SUFFIX_SEI | 補助情報 (前、後) |
| 41〜47 | RSV_NVCL41〜47 | 予約 (非 VCL) |
| 48〜63 | UNSPEC48〜63 | 規格で決めない (アプリケーションが使う) |

例のファイルでは、`fromhevc.heic` は 20 (IDR_N_LP)、テストデータの `single.heic` と `multi.heic` は `26 01` で 19 (IDR_W_RADL) です。

```
00000138: 0000 001c 6d64 6174 0000 0010 2601 4944  ....mdat....&.ID
```

`single.heic` の mdat の中身は、長さ 16 の NAL ユニット 1 つです。ヘッダの後ろは、テスト用に入れた文字列で、復号できるデータではありません。

## 特別な値と決まり

| 場所 | 値 | 意味 |
|---|---|---|
| ipma の property_index | 0 | どの property も指さない。番号は 1 から |
| ipma の essential | 1 | 理解できなければ item を扱ってはいけない |
| ipma の flags のビット 0 | 0 / 1 | property_index が 7 ビット (127 まで) / 15 ビット (32767 まで) |
| ipma の version | 0 / 1 | item_ID が 16 / 32 ビット |
| infe の version | 2 / 3 | item_ID が 16 / 32 ビット。libheif は、HEIF では version 0 と 1 を使えないと注記している |
| infe の flags のビット 0 | 1 | 隠し item (単独で見せない。タイルなど) |
| infe の item_type | `mime` | item_name の後に content_type と content_encoding が続く |
| infe の item_type | `uri ` | item_name の後に item_uri_type が続く |
| irot | 下位 2 ビット | 90 度単位の反時計回りの回転。libheif は残りのビットを捨てる。FullBox ではない |
| imir | ビット 0 | 0 は上下の反転、1 は左右の反転 (libheif の解釈)。FullBox ではない |
| clap | 分子と分母の組 4 つ | 幅、高さ、中心の横と縦のずれ。中心のずれは負になれる |
| ImageGrid の version | 0 | 0 以外は libheif が読まない |
| ImageGrid の flags のビット 0 | 0 / 1 | 出力の幅と高さが 16 / 32 ビット |
| ImageGrid の rows_minus_one, columns_minus_one | 0〜255 | 行と列は 1〜256 |
| Exif の item のデータ | 先頭 4 バイト | TIFF ヘッダまでのずれ。その後に Exif |
| hvcC の general_level_idc | 30 倍 | 30 がレベル 1、60 がレベル 2、93 がレベル 3.1 |
| hvcC の lengthSizeMinusOne | n | mdat の NAL ユニットの前の長さが n + 1 バイト |
| hvcC の NAL ユニットの配列の先頭バイト | ビット 7、6 | array_completeness、reserved (0) |
| meta の hdlr | `pict` | 画像の item を持つ meta |
| pitm | item_ID | 主画像の item |

![irot と imir の値](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-irot-imir.svg)

![ImageGrid と multi.heic のタイル](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-grid.svg)

`multi.heic` の ipma は、8 つの item に property を付けます。

```
00000374: 0000 003a 6970 6d61 0000 0000 0000 0008  ...:ipma........
00000384: 0001 0203 0800 0202 8104 0003 0281 0400  ................
00000394: 0402 8104 0005 0281 0400 0602 8205 0007  ................
000003a4: 0381 0486 0008 0381 0487                 ..........
```

item 1 (グリッド) は `03`、`08` (ispe と colr、どちらも essential でない)。item 2 は `81` (essential、hvcC) と `04` です。item 7 の `86` と item 8 の `87` は、essential の auxC (透過と深度) です。Exif の item 9 は ipma に出てきません。

`multi.heic` のサムネイル (item 6) は、iloc で 2 つの extent (15 バイトと 11 バイト) に分かれています。

```
000003f6: 0000 0009 2601 5448 554d 422d 4100 0000  ....&.THUMB-A...
00000406: 0902 0154 4855 4d42 2d42                 ...THUMB-B
```

最初の extent は、長さ 9 の NAL ユニットと、次の NAL ユニットの長さの前半 `00 00` で終わっています。長さの後半 `00 09` は 2 つ目の extent の先頭です。extent をつなげてから NAL ユニットに分けないと、2 つ目の NAL ユニットを読み違えます。

![extent をまたぐ NAL ユニットの長さ](https://raw.githubusercontent.com/wiki/yoya/IO_HEIF/images/heif-extents.svg)

# レベル 4: 実務

## 表示までの手順

1. ftyp のブランドを見て、扱える HEIF か確かめます。
2. pitm の item (主画像) を探し、infe で種類を見ます。
3. `hvc1` なら、iloc でデータを取り出し、hvcC の VPS・SPS・PPS を前に付けて HEVC の復号器に渡します。`grid` などの派生画像なら、`dimg` で材料の item を集めてそれぞれ復号し、組み立てます。
4. ipma の property のうち、変換のもの (clap、irot、imir) を並んだ順に適用します。
5. `auxl` で主画像を指す透過の item があれば、それも復号して合わせます。
6. colr で色を合わせます。

essential の property で知らないものがあれば、その item は表示しません。

## 版や拡張の違い

- 10 ビットや 4:4:4 の画像は `heix` のブランドで、hvcC のプロファイルが Main 10 や RExt になります。
- 画像シーケンス (`msf1`、`hevc`) は、MP4 と同じく moov の track で画像の列を持ちます。track の handler は `pict` です。
- item や property が 65535 を超えるときは、iloc v2、infe v3、ipma v1、iref v1 の 32 ビットの ID を使います。
- property が 127 個を超えると、ipma の flags のビット 0 を立てて 15 ビットの番号を使います。

## よくある落とし穴・互換性

- hvcC の reserved のビット: NAL ユニットの配列の 2 ビット目は仕様では 0 ですが、libheif 1.23 は 1 を書きます (`libheif.heic` でも 1)。IO_ISOBMFF は、`restrict` が無ければこの値を `reserved` に残してそのまま書き戻します。
- サムネイルの大きさ: libheif はサムネイルを符号化しやすい大きさで作り、clap で切り取ります。ispe だけを見ると大きさを間違えます。
- 回転: irot と imir は画像そのものではなく property なので、無視すると向きが変わります。
- ICC と nclx: colr が 2 つ (nclx と prof) ある画像もあります。
- Exif の位置: Exif の item のデータの先頭 4 バイトは、TIFF ヘッダまでのずれです。そのまま Exif として読むと失敗します。
- mdat の位置: libheif は mdat を最後に、IO_HEIF の `fromHEVC()` は meta より前に置きます。どちらも正しい形です。

## 安全 (攻撃に使われる点)

- 大きさ: ispe やグリッドの出力の大きさを巨大にして、復号の前に大量のメモリを取らせます。出力の大きさに上限を設けます。
- 参照の輪: `dimg` で自分自身を材料にしたり、輪にしたりできます。たどった item を覚えておきます。
- property の番号: ipma の番号が ipco の数を超えることがあります。
- データの位置: iloc の範囲がファイルや idat の外を指すことがあります。
- 共通の注意は [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の「安全」にあります。

## 実装による違い

| 点 | libheif 1.23.7 | FFmpeg | IO_ISOBMFF / IO_HEIF |
|---|---|---|---|
| hvcC の NAL ユニットの配列の array_completeness | ビット 6 (仕様の reserved の位置) で読み書きする | ビット 7 に書く (libavformat/hevc.c) | ビット 7 を `array_completeness`、ビット 6 を `reserved` として読み、そのまま書き戻す |
| irot と imir | FullBox として読まない。irot は下位 2 ビットだけ使う | | irot は読む (`angle`)。imir は生のまま |
| infe の version 0 と 1 | コードの注記で「HEIF では使えない」としている | | 読める。version 1 以下では item_type を読まない |
| iloc の extent の数 | 1 つの item に 32 まで | | 制限なし |
| 画像の大きさ | 32768 × 32768 画素まで | | 制限なし (復号しない) |
| item の数 | 1000 まで | | 制限なし |
| グリッドのタイルの数 | 4096 × 4096 まで | | 制限なし |
| 1 つの box の子の数 | 100 まで | | 制限なし |
| box の入れ子 | 20 段まで | | 制限なし |

libheif の上限は libheif/security_limits.cc の既定値で、`heif_context_set_security_limits()` で変えられます。

libheif がビット 6 に書くので、libheif で作った HEIC の hvcC は、NAL ユニットの配列の先頭バイトが `0x60` (VPS)、`0x61` (SPS)、`0x62` (PPS) になります。仕様どおりに読むと、array_completeness が 0 で reserved が 1 です。FFmpeg が書くと `0xa0` (array_completeness 1、reserved 0、VPS) のようになり、テストデータの `multi.heic` もこの形です。

## 有名な脆弱性

| CVE | 実装 | 中身 |
|---|---|---|
| [CVE-2020-23109](https://www.cve.org/CVERecord?id=CVE-2020-23109) | libheif 1.6.2 | 色空間の変換でのバッファオーバーフロー |
| [CVE-2023-29659](https://www.cve.org/CVERecord?id=CVE-2023-29659) | libheif 1.15.1 | 分数の丸め (`Fraction::round()`) での浮動小数点の例外 。サービス拒否になる |
| [CVE-2025-68431](https://www.cve.org/CVERecord?id=CVE-2025-68431) | libheif 1.21.0 より前 | `iovl` の重ね合わせで、行の長さが負になって範囲外を読む |
| [CVE-2026-32740](https://www.cve.org/CVERecord?id=CVE-2026-32740) | libheif 1.21.2 まで | グリッドのタイルを並べるときのヒープの範囲外への書き込み (高さが奇数のタイルの 1×4 のグリッド)。1.22.0 で修正 |
| [CVE-2026-32741](https://www.cve.org/CVERecord?id=CVE-2026-32741) | libheif 1.21.2 まで | マスクの item (`mski`) の復号で、iloc の extent の長さのままコピーする。1.22.0 で修正 |
| [CVE-2026-48029](https://www.cve.org/CVERecord?id=CVE-2026-48029) | libheif 1.19.0〜1.21.2 | グリッドのタイルの復号で、irot によるタイルの座標の計算が負に回り込み、範囲外を読む。1.22.0 で修正 |

どれも派生画像 (grid、iovl) や変換の property (clap、irot)、新しい item (mski) の組み合わせで起きています。property と参照で 1 枚の画像を組み立てる HEIF の作りでは、組み合わせの数だけ確かめることが増えます。

## 道具

| 道具 | 使い方 |
|---|---|
| `php sample/heiftree.php -f file.heic` | property と item の一覧 |
| `php sample/heifdump.php -f file.heic` | box の木を値と一緒に出す |
| `php sample/heiftohevc.php -f file.heic` | item の一覧。`-i` で選んだ item を HEVC のバイトストリームで出す |
| `heif-info file.heic` | libheif で主画像、サムネイル、透過、色の情報を出す |
| `heif-enc -t 32 in.png -o out.heic` | サムネイル付きの HEIC を作る (`--cut-tiles 64` でグリッド) |
| `heif-dec file.heic out.png` | PNG などに復号する |
| `ffmpeg -i file.hevc ...` | IO_HEIF で取り出した HEVC を確かめる |

## IO_HEIF でどこまで読めるか

box と property の解釈は IO_ISOBMFF が行い、上の表の property は imir 以外を読みます。`tree()` はグリッドの idat の中身も出します。
IO_HEIF が足すのは HEVC との変換で、1 枚の画像の HEIC を作ることと、hvcC を持つ item を HEVC で取り出すことができます。
グリッドの組み立てや画像の復号はしません。細かい制限は [[設計|Design]] の「既知の制限」と、[IO_ISOBMFF の既知の制限](https://github.com/yoya/IO_ISOBMFF/wiki/Design#既知の制限) にあります。

## グリッド画像の primary item から何を取り出せるか

`multi.heic` の主画像 (pitm) は `grid` の item です。この item の extent を取り出しても、4 枚のタイルの HEVC のデータは出てきません。`idat` に入っているのは、グリッドの行と列の数と出力の大きさを書いた 8 バイトだけで、タイルは `dimg` の参照先の item にあります。参照の並びがタイルの並び (左上から行ごと) です。

同じファイルには、自分の `hvcC` を持つサムネイルもあり、そのデータは 2 つの extent に分かれています。タイルの順は `dimg` の並び、1 つの item の中のバイトの順は extent の並び、NAL ユニットの区切りは前に付いた長さで決まります。

```mermaid
flowchart TD
A["pitm が指す grid"] -->|iloc| B["idat のグリッド記述子"]
A -->|dimg| C["配置順の 4 タイル"]
C --> D["各タイルの符号列"]
B --> E["出力キャンバス"]
D --> E
```

[テストデータ生成コード](https://github.com/yoya/IO_HEIF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_HEIF/blob/master/tests/run.php)

## うんちく

- Apple の HEIC: WWDC 2017 のセッション 513 で、Apple は iOS 11 の写真を HEVC の HEIF (拡張子 .HEIC) で保存すると説明しました。写真は 512 × 512 のタイルのグリッドで、320 × 240 の HEVC のサムネイルを持ち、深度は XMP のメタデータを付けたモノクロの補助画像です。HEVC の Main Still Picture プロファイルを使い、JPEG のおよそ半分の大きさになるとしています。
- 同じ box の名前の空間: item property の `aebr`、`afbr`、`dobr`、`fobr`、`wbbr`、`pano` は、entity group にも同じ 4 文字の名前があります (ブラケット撮影の組と、その 1 枚ずつの情報)。
- ブランドの大文字: MIAF のブランド (`MiHB` など) と AVIF のプロファイルのブランド (`MA1B`、`MA1A`) は大文字を含みます。ブランドは大文字と小文字を区別するので、比べるときに小文字にしてはいけません。
- テストデータの中身: `single.heic` と `multi.heic` の NAL ユニットは、ヘッダの後ろが `IDR-SLICE-DATA` や `TILE-1` のような文字列です。IO_HEIF のテストは box の作りだけを確かめるので、復号できる HEVC でなくてかまいません。

## 仕様

- ISO/IEC 23008-12 Image File Format (HEIF、有償)
- ISO/IEC 14496-15 (hvcC などの、NAL ユニットの符号化を ISOBMFF に入れる決まり、有償)
- ISO/IEC 23000-22 MIAF (HEIF の使い方を絞った規格、有償)
- [Nokia の HEIF の技術情報](https://nokiatech.github.io/heif/technical.html) (ブランドと MIME タイプの表など)
- [MP4RA の item property の登録簿](https://mp4ra.org/registered-types/item-properties)
- [libheif](https://github.com/strukturag/libheif) (HEIF の読み書きの実装)
- [MP4RA の登録簿のデータ](https://github.com/mp4ra/mp4ra.github.io/tree/main/CSV) (item の種類、property、参照、entity group、ブランド。2026 年 11 月 20 日の版)
- [libheif 1.23.7 の security_limits.cc](https://github.com/strukturag/libheif/blob/master/libheif/security_limits.cc) (既定の上限)、box.cc (infe、irot、imir)、codecs/hevc_boxes.cc (hvcC)、context.cc (auxC の URN、`prem`)、api/libheif/heif_properties.h (imir の軸)、heif_metadata.h (Exif の先頭 4 バイト)
- [FFmpeg libavformat/hevc.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/hevc.c) (hvcC の書き方) と [libavcodec/hevc/hevc.h](https://github.com/FFmpeg/FFmpeg/blob/master/libavcodec/hevc/hevc.h) (NAL ユニットの種類)
- [CVE の記録 (cve.org)](https://www.cve.org/) (上の表の各 CVE)
- [Apple WWDC 2017 セッション 513「High Efficiency Image File Format」](https://developer.apple.com/videos/play/wwdc2017/513/)
