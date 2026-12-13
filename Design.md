[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_HEIF` | `IO_ISOBMFF` の派生。`fromHEVC()`, `toHEVC()`, `getHEVC()`, `getHEVCBuildInfo()` を足す |
| `IO_HEIF_HEVC` | IO_HEVC で HEVC を解釈し、fromHEVC に要るもの (mdat のデータ、ispe、pasp、hvcC) を作る |
| `IO_ISOBMFF` (別パッケージ) | box の木の parse / build / dump / tree、iloc のオフセットの書き直し |
| `IO_HEVC`, `IO_HEVC_Bit` (別パッケージ) | HEVC の NAL ユニットと SPS の解釈 |
| `IO_Bit`, `IO_ICC` (別パッケージ) | ビット単位の読み書き / ICC プロファイルの表示 |

## IO_ISOBMFF との関係

```
IO_ISOBMFF          box の parse / build / dump / tree、iloc の書き直し
 ├─ IO_HEIF         fromHEVC(), toHEVC(), getHEVC(), getHEVCBuildInfo() を足す
 └─ IO_AVIF         何も足さない
```

- `IO_HEIF` は `IO_ISOBMFF` のメソッドを上書きしていません。`parse()`, `build()`, `dump()`, `tree()`, `getBoxesByTypes()` などはすべて IO_ISOBMFF のものです。
  box の配列のキー、`propTree` / `itemTree` の形、オプション、既知の制限は [IO_ISOBMFF の設計](https://github.com/yoya/IO_ISOBMFF/wiki/Design) を見てください。
- `fromHEVC()` は、IO_ISOBMFF の box の配列の形で木を組み立てて `boxTree` に入れます。書き出しは IO_ISOBMFF の `build()` です。
- `toHEVC()` と `getHEVC()` は、IO_ISOBMFF が parse した `boxTree` と `_isobmffData` を直接読みます。`fromHEVC()` で作った木では、`_isobmffData` の代わりに mdat の `data` を読みます。
- `sample/` の heifdump, heiftree, heifitems, heifprops, heifrebuild, heifdelbox, heifaddiccp は、IO_ISOBMFF の `isobmff*.php` のクラス名を `IO_HEIF` に替えたものです。

## fromHEVC が作る box

`fromHEVC($hevcdata)` は、次の木を `boxTree` に入れます (`_offset` は無い)。item は 1 つで、item ID は 1 です。

```
ftyp   major:heic  alt:mif1, heic
mdat   最初の IDR ピクチャの NAL ユニット (4 バイトの長さ + NAL ユニット)
meta
  hdlr   componentSubType:pict  componentName:"IO_HEIF pict Handler"
  pitm   itemID:1
  iloc   version:0  offsetSize:4 lengthSize:4 baseOffsetSize:0
           itemID:1 extent: offset 0 (build で書き直す), length mdat のデータの長さ
  iinf   infe version:2  itemID:1 itemType:hvc1 itemName:Image
  iprp
    ipco   [1] ispe  [2] pasp  [3] hvcC
    ipma   item 1: ispe (essential 0), pasp (essential 0), hvcC (essential 1)
```

- IDR ピクチャは、NAL の種類 19 (IDR_W_RADL) を探し、無ければ 20 (IDR_N_LP) を探します。どちらも無ければ例外です。
- ispe の幅と高さは、SPS の `pic_width_in_luma_samples` と `pic_height_in_luma_samples` です。
- pasp は 1:1 に決めています。
- hvcC は、VPS・SPS・PPS (種類 32, 33, 34) の最初の NAL ユニットを 1 つずつ持ちます。profile・tier・level・chroma・ビット深度は SPS から、
  profile_compatibility_flags と constraint_indicator_flags は SPS の先頭 4 バイトの後ろから読みます。
  それ以外は固定です (`parallelismType` 3、`numTemporalLayers` 1、`temporalIdNested` 1、`lengthSizeMinusOne` 3、`avgFrameRate` と `constantFrameRate` 0)。
- mdat と iloc の item に、`_mdatId` (1) と `_offsetRelative` (8、mdat のヘッダの後ろ) を入れておきます。
  これで IO_ISOBMFF の `build()` が、mdat を書いた位置から iloc の extent_offset を書き直します。

mdat は meta より前に置きます。

## toHEVC の流れ

1. `getHEVCBuildInfo($this->boxTree)` で、iloc・ipco・ipma から item ごとの情報を集めます (下の表)。
2. `$opts` から item を選びます。`ItemID` があればそれ、無ければ `RoleType` で選びます。

   | RoleType | 選ぶ item |
   |---|---|
   | `master`, `primary`, `pitm` | pitm の item。pitm の box がちょうど 1 つでないと例外 |
   | `thumbnail`, `thmb` | thmb の fromItemID (サムネイルの item)。thmb の box がちょうど 1 つでないと例外 |
   | `aux`, `auxl`, `auxiliary` | auxC の `auxType` が `$opts["urn"]` と同じ item のうち最初のもの。`urn` が無いと例外 |

   知らない RoleType や、item が決まらないとき、その item に iloc か hvcC が無いときは例外です。
3. その item の hvcC の NAL ユニットを、配列の順に、それぞれ開始コード `00 00 00 01` を付けて並べます。
4. iloc の extent のデータを順につなぎます。construction_method 0 はファイルの先頭から、1 は idat の中身 (ヘッダの直後) の先頭から数えます。
   外部参照 (data_reference_index が 0 以外)、それ以外の construction_method、idat が 1 つでないとき、extent が範囲の外に出るときは例外です。
5. つないだデータを、hvcC の `lengthSizeMinusOne` から決まる長さの欄 (1、2、4 バイト) + NAL ユニットの列として読み、それぞれ開始コードを付けて並べます。
   長さの欄が 3 バイト、データが空、長さの欄や NAL ユニットが途中で切れているときは例外です。

`getHEVC()` はこの結果を文字列で返します。`toHEVC()` は `getHEVC()` の結果を標準出力に書き (`echo`)、返り値はありません。全体を作り終えてから書くので、例外のときは何も出しません。

## getHEVCBuildInfo の返り値

| キー | 内容 |
|---|---|
| `iloc` | item ID → `["extents" => [[オフセット, 長さ], ...]]`。オフセットは base_offset + extent_offset。construction_method と data_reference_index が 0 でなければ、`constructionMethod`, `dataReferenceIndex` も入る |
| `ipco` | property 番号 (1 から) → `["type" => type, ...]`。hvcC は `nals` (NAL ユニットのバイト列の配列)、`profile`, `chrome` (chromaFormat)、長さの欄が 4 バイトでなければ `lengthSize`、ispe は `width`, `height`、auxC は `auxType`, `auxSubType` |
| `ipma` | item ID → property 番号の配列 |
| `hvcC` | item ID → その item の hvcC の `ipco` の要素 |
| `auxC` | item ID → その item の auxC の `ipco` の要素 |

`ipco` の hvcC のキーは `chroma` でなく `chrome` です。

# 既知の制限

- IO_ISOBMFF の制限をそのまま受け継ぐ ([IO_ISOBMFF の既知の制限](https://github.com/yoya/IO_ISOBMFF/wiki/Design#既知の制限))。
- `fromHEVC()` は最初の IDR の NAL ユニット 1 つだけを使う。複数のスライスに分かれたピクチャは壊れた画像になり、SEI なども入らない。
- `fromHEVC()` は clap を作らない。SPS の conformance window で切り取る大きさのストリームでは、ispe が切り取る前の大きさになる。
- `fromHEVC()` は VPS、SPS、PPS がそろっていないと、欠けている種類を示す例外 (`missing HEVC parameter set: PPS` など) を投げる。
- `toHEVC()` は hvcC を持つ item だけを取り出せる。hvcC の無い item (grid などの派生画像や Exif) を指定すると例外になる。grid は元のタイルの item を指定する。
- `toHEVC()` は結果を返さずに標準出力に書く。文字列で欲しいときは `getHEVC()` を使う。
- サムネイルが複数あるファイルでは `RoleType` の `thumbnail` は使えない (`ItemID` で指定する)。
