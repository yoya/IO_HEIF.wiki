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
| 3. 詳細 | パーサを書く・直す人 | iprp / ipco / ipma、主な property、hvcC、参照の種類、グリッド |
| 4. 実務 | 実際のファイルを扱う人 | 表示までの手順、版や拡張、落とし穴、安全、道具 |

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

- **item**: 画像 1 枚や Exif のような、データのまとまりです。番号 (item ID) と種類 (`hvc1` など) を持ちます。
- **property**: item の性質 (幅と高さ、色、HEVC の設定など) です。ipco に一列に並べ、ipma で「どの item にどの property が付くか」を表します。同じ property を複数の item で共有できます。
- **参照**: iref で item どうしを結びます (「item 3 は item 1 のサムネイル」など)。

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

- **ipco**: property の box をただ並べたものです (FullBox ではない)。並んだ順に 1 から番号が付きます。
- **ipma** (FullBox): item ごとに、付ける property の番号の列を持ちます。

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

- **hvcC の reserved のビット**: NAL ユニットの配列の 2 ビット目は仕様では 0 ですが、libheif 1.23 は 1 を書きます (`libheif.heic` でも 1)。IO_ISOBMFF は、`restrict` が無ければこの値を `reserved` に残してそのまま書き戻します。
- **サムネイルの大きさ**: libheif はサムネイルを符号化しやすい大きさで作り、clap で切り取ります。ispe だけを見ると大きさを間違えます。
- **回転**: irot と imir は画像そのものではなく property なので、無視すると向きが変わります。
- **ICC と nclx**: colr が 2 つ (nclx と prof) ある画像もあります。
- **Exif の位置**: Exif の item のデータの先頭 4 バイトは、TIFF ヘッダまでのずれです。そのまま Exif として読むと失敗します。
- **mdat の位置**: libheif は mdat を最後に、IO_HEIF の `fromHEVC()` は meta より前に置きます。どちらも正しい形です。

## 安全 (攻撃に使われる点)

- **大きさ**: ispe やグリッドの出力の大きさを巨大にして、復号の前に大量のメモリを取らせます。出力の大きさに上限を設けます。
- **参照の輪**: `dimg` で自分自身を材料にしたり、輪にしたりできます。たどった item を覚えておきます。
- **property の番号**: ipma の番号が ipco の数を超えることがあります。
- **データの位置**: iloc の範囲がファイルや idat の外を指すことがあります。
- 共通の注意は [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の「安全」にあります。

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

`multi.heic` の primary item は `grid`。その item の extent を取り出しても、4 枚分の HEVC 符号列は得られない。`idat` に入っているのはグリッドの行列数と出力寸法を持つ派生画像の記述子で、タイルは `dimg` の参照先にある。参照の順番がタイルの配置順になる。

同じファイルには独自の `hvcC` を持つサムネイルもあり、そのデータは 2 extent に分かれている。タイルを選ぶ順序、1 item 内で extent を連結する順序、NAL unit の区切りはそれぞれ別の情報から決まる。

```mermaid
flowchart TD
A["pitm が指す grid"] -->|iloc| B["idat のグリッド記述子"]
A -->|dimg| C["配置順の 4 タイル"]
C --> D["各タイルの符号列"]
B --> E["出力キャンバス"]
D --> E
```

[テストデータ生成コード](https://github.com/yoya/IO_HEIF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_HEIF/blob/master/tests/run.php)

## 仕様

- ISO/IEC 23008-12 Image File Format (HEIF、有償)
- ISO/IEC 14496-15 (hvcC などの、NAL ユニットの符号化を ISOBMFF に入れる決まり、有償)
- ISO/IEC 23000-22 MIAF (HEIF の使い方を絞った規格、有償)
- [Nokia の HEIF の技術情報](https://nokiatech.github.io/heif/technical.html) (ブランドと MIME タイプの表など)
- [MP4RA の item property の登録簿](https://mp4ra.org/registered-types/item-properties)
- [libheif](https://github.com/strukturag/libheif) (HEIF の読み書きの実装)
