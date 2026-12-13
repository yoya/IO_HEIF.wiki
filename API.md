[[Home]] > [[機能|API]]

# 機能

IO_HEIF が足したメソッドの一覧です。fromHEVC が作る box と toHEVC の流れは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。
`parse()`, `build()`, `dump()`, `tree()`, `getBoxesByTypes()`, `removeBoxByType()`, `appendICCProfile()` などの継承したメソッドとプロパティは、[IO_ISOBMFF の機能](https://github.com/yoya/IO_ISOBMFF/wiki/API) を見てください。

## IO_HEIF

| メソッド | 内容 |
|---|---|
| `fromHEVC($hevcdata, $opts = array())` | HEVC のバイトストリーム (Annex B) の最初の IDR ピクチャから、1 枚の画像の box の木を `boxTree` に入れる。書き出すには続けて `build()`。VPS・SPS・PPS のどれかが無いと例外。`$opts` は使わない |
| `toHEVC($opts = array())` | `getHEVC($opts)` の結果を標準出力に書く。返り値は無い。例外のときは何も書かない |
| `getHEVC($opts = array())` | 選んだ item を HEVC のバイトストリームにして文字列で返す。`$opts` は下の表 |
| `getHEVCBuildInfo($boxList)` | iloc・ipco・ipma から、item ごとの extent、property、hvcC、auxC の表を作って返す ([設計](https://github.com/yoya/IO_HEIF/wiki/Design) の「getHEVCBuildInfo の返り値」) |
| `getHEVCBuildInfoBoxList($boxList)` / `getHEVCBuildInfoBox($box)` | `getHEVCBuildInfo()` の中で使う |

`toHEVC()` と `getHEVC()` の `$opts` です。

| キー | 内容 |
|---|---|
| `ItemID` | 取り出す item ID。`RoleType` より優先する |
| `RoleType` | `master` / `primary` / `pitm` (主画像)、`thumbnail` / `thmb` (サムネイル)、`aux` / `auxl` / `auxiliary` (補助画像) |
| `urn` | `RoleType` が補助画像のとき必須。auxC の auxType (例: `urn:mpeg:hevc:2015:auxid:1` は透過) |

## IO_HEIF_HEVC

`fromHEVC()` の中で使います。

| メソッド | 内容 |
|---|---|
| `input($hevcdata)` | IO_HEVC で HEVC を parse して持つ |
| `getMDATdata()` | 最初の IDR (19、無ければ 20) の NAL ユニットに 4 バイトの長さを付けたもの。どちらも無ければ例外 |
| `getISPE()` | SPS の画像の大きさの ispe。SPS が無ければ例外 |
| `getPASP()` | 1:1 の pasp |
| `getHEVCConfig()` | VPS・SPS・PPS から作った hvcC。どれかが無ければ例外 |

| プロパティ | 内容 |
|---|---|
| `hevc` | `input()` で作った `IO_HEVC` |
