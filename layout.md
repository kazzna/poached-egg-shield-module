# Poached Egg キーボードレイアウト仕様書 (Layout Specification)

## poached-eggs について

[poached-eggs](https://site.omuken.me/poached-eggs/) は、omuken（wegg氏）が製作するコンパクトな無線左右分割型オーソリニア（格子配列）キーボードです。

### 物理キー仕様

- **総キー数**: 計50キー（左右各25キー）です。
- **キーピッチ**: 17.5mm（狭ピッチのコンパクト設計）です。
- **キーロールオーバー**: Nキーロールオーバー（NKRO / 全キー同時押し対応）です。各キースイッチにダイオード（col2row）を搭載しており、ハードウェア的にゴーストフリーで全キーの同時押しが可能です（ZMKにて `CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y` を有効化）。
- **物理配置の特徴**:
  - 行（Row）: 縦4行（Row 1〜Row 4）で構成されています。
  - 列（Column）: 片側7列（中央から外端へ向かって列0〜列6）で構成されています。
    - 列1〜列6（中央〜外端）: 各行にキーが配置され、Row 1〜Row 3 は各6キー、最下段（Row 4）を含め全行にキーが存在します。
    - 列0（親指列・最中央）: 最下段（Row 4）のみにキーが配置され、1〜3行目は物理キーが存在しません（❌）。
    - 最下段（Row 4）: 列0〜列6の計7キー（左右合わせて14キー）が1直線に並ぶ構成となっています。

### キー識別体系 (Key ID)

キー配置の議論や仕様書内での指定を一意かつ簡潔に行うため、以下の規則で各キーにIDを割り当てます。

- **命名規則**: `<手><行><列>`
  - `<手>`: 左手は `l`、右手は `r` と表記します。
  - `<行>`: 上段から順に `1`〜`4` と表記します（Row 1〜Row 4）。
  - `<列>`:
    - **Row 1〜Row 3（上段〜下段）**: 内側（中央寄り）を `1`、外側（外端寄り）に向かって順に `2`〜`6` と表記します。
    - **Row 4（最下段・親指行）**: 一番中央寄りのキーを `0` とし、外側に向かって順に `1`〜`6` と表記します（外端キーが全行共通で `6` に揃います）。
  - 左右対称のナンバリングです。

#### キー番号対応マトリクス表

|| 左端<br>(列6) | 左小指<br>(列5) | 左薬指<br>(列4) | 左中指<br>(列3) | 左人指<br>(列2) | 左中央<br>(列1) | 左親指<br>(列0) | 右親指<br>(列0) | 右中央<br>(列1) | 右人指<br>(列2) | 右中指<br>(列3) | 右薬指<br>(列4) | 右小指<br>(列5) | 右端<br>(列6) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 上段<br>(行1) | l16 | l15 | l14 | l13 | l12 | l11 | ❌ | ❌ | r11 | r12 | r13 | r14 | r15 | r16 |
| 中段<br>(行2) | l26 | l25 | l24 | l23 | l22 | l21 | ❌ | ❌ | r21 | r22 | r23 | r24 | r25 | r26 |
| 下段<br>(行3) | l36 | l35 | l34 | l33 | l32 | l31 | ❌ | ❌ | r31 | r32 | r33 | r34 | r35 | r36 |
| 最下段<br>(行4) | l46 | l45 | l44 | l43 | l42 | l41 | l40 | r40 | r41 | r42 | r43 | r44 | r45 | r46 |

## 凡例

- `[none]`: 何も送信しない無効なキー（空欄と同様）。
- `MO(n)`: キーを押している間（ホールド中）のみ一時的に Layer n を有効化する（モメンタリ動作）。
- `TO(n)`: Layer n に切り替えてそのまま固定する（レイヤー移動・復帰）。
- 文字・記号キーは下記表の表記ルールに従い Shift による出力文字の変更を行う。
- 文字・記号以外のキーは Shift 付与を表記せず、状態に合わせた Shift 付与を実施する。
  - 対象キーは以下の通り
    - **カーソル・移動**: 矢印 (← / → / ↑ / ↓), Home, End, Page Up, Page Down
    - **編集・基本制御**: Enter, Space, Tab, Esc, Bspc, Del, Insert, Menu
    - **ファンクション**: F1 〜 F12
    - **特殊・ロック**: PrintScreen, Pause, ScrollLock, CapsLock
    - **ロータリーエンコーダー**: 音量 (アップ / ダウン / ミュート), 明るさ (アップ / ダウン), スクロール (水平 / 垂直)

|表記|単押し|Shift + 単押し|長押し|Shift + 長押し|
|:-:|:-:|:-:|:-:|:-:|
|0|0|0|0|0|
|k <strong>K</strong>|k|K|k|K|
|6 <strong>&</strong>|6|&|6|&|
|←|←|Shift + ←|←|Shift + ←|
|Shift + ↓|Shift + ↓|Shift + ↓|Shift + ↓|Shift + ↓|
|t <strong>T</strong><br><ins>L-Shift</ins>|t|T|L-Shift|Shift + L-Shift|
|4 <br><ins>R-Ctrl</ins>|4|4|R-Ctrl|Shift + R-Ctrl|
|<ins>L-Alt</ins>|\[none]|\[none]|L-Alt|Shift + L-Alt|
||\[none]|\[none]|\[none]|\[none]|

### Layer 0: Clandor

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
||q <strong>Q</strong>|w <strong>W</strong>|r <strong>R</strong>|d <strong>D</strong>|f <strong>F</strong>|❌|❌|b <strong>B</strong>|j <strong>J</strong>|u <strong>U</strong>|p <strong>P</strong>|l <strong>L</strong>||
|\` <strong>~</strong>|a <strong>A</strong>|t <strong>T</strong>|s <strong>S</strong>|h <strong>H</strong>|y <strong>Y</strong>|❌|❌|g <strong>G</strong>|n <strong>N</strong>|e <strong>E</strong>|o <strong>O</strong>|i <strong>I</strong>|' <strong>"</strong>|
|L-Gui|z <strong>Z</strong>|x <strong>X</strong>|c <strong>C</strong>|m <strong>M</strong>|v <strong>V</strong>|❌|❌|- <strong>_</strong>|k <strong>K</strong>|, <strong>\<</strong>|. <strong>\></strong>|/ <strong>?</strong>|R-Gui|
|L-Alt|L-Ctrl|Tab|Bspc|Space<br><ins>L-Shift</ins>|Enter<br><ins>MO(1)</ins>|MO(8)|MO(8)|Enter<br><ins>MO(1)</ins>|Space<br><ins>R-Shift</ins>|Bspc|Esc|R-Ctrl|R-Alt|

- `l23` (s) + `l22` (h)
  - `MO(5)` **Layer 5: Neovim**

### Layer 1: Clandor-Symbols

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Tab|1|2|3|4|5|❌|❌|6|7|8|9|0|Bspc|
|Esc|!|@|#|$|%|❌|❌|^|&|\*|\(|\)|\||
|CapsLock|+|-| \\ |\'|\"|❌|❌|\{|\}|\_|=|↑|Enter|
|MO(1)|\[|L-Ctrl|L-Alt|L-Gui|Space|MO(8)|MO(8)|Space|R-Gui|\]|←|↓|→|

### Layer 2: Plover

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
| :-: | :-: | :-: | :-: | :-: | :-: | :---: | :---: | :-: | :-: | :-: | :-: | :-: | :-: |
| a <strong>A</strong> | b <strong>B</strong> | c <strong>C</strong> | d <strong>D</strong> | e <strong>E</strong> | f <strong>F</strong> | ❌️ | ❌️ | g <strong>G</strong> | h <strong>H</strong> | i <strong>I</strong> | j <strong>J</strong> | k <strong>K</strong> | l <strong>L</strong> |
| m <strong>M</strong> | n <strong>N</strong> | o <strong>O</strong> | p <strong>P</strong> | q <strong>Q</strong> | r <strong>R</strong> | ❌️ | ❌️ | s <strong>S</strong> | t <strong>T</strong> | u <strong>U</strong> | v <strong>V</strong> | w <strong>W</strong> | x <strong>X</strong> |
| L-Shift | , <strong>\<</strong> | Space | y <strong>Y</strong> | z <strong>Z</strong> | 0 <strong>\)</strong> | ❌️ | ❌️ | 1 <strong>!</strong> | 2 <strong>@</strong> | 3 <strong>#</strong> | Enter | . <strong>\></strong> | R-Shift |
| L-Ctrl | L-Alt | L-Gui | 4 <strong>$</strong> | 5 <strong>%</strong> | 6 <strong>^</strong> | MO(8) | MO(8) | 7 <strong>\&</strong> | 8 <strong>\*</strong> | 9 <strong>\(</strong> | R-Gui | R-Alt | R-Ctrl |

### Layer 3: [Graphite](https://github.com/rdavison/graphite-layout)

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
||b <strong>B</strong>|l <strong>L</strong>|d <strong>D</strong>|w <strong>W</strong>|z <strong>Z</strong>| ❌ | ❌ |, <strong>!</strong>|f <strong>F</strong>|o <strong>O</strong>|u <strong>U</strong>|j <strong>J</strong>||
|` <strong>~</strong>|n <strong>N</strong>|r <strong>R</strong>|t <strong>T</strong>|s <strong>S</strong>|g <strong>G</strong>| ❌ | ❌ |y <strong>Y</strong>|h <strong>H</strong>|a <strong>A</strong>|e <strong>E</strong>|i <strong>I</strong>|' <strong>"</strong>|
|L-Gui|q <strong>Q</strong>|x <strong>X</strong>|p <strong>P</strong>|c <strong>C</strong>|v <strong>V</strong>| ❌ | ❌ |k <strong>K</strong>|m <strong>M</strong>|. <strong>?</strong>|- <strong>_</strong>|/ <strong>\\</strong>|R-Gui|
|L-Alt|L-Ctrl|Tab|Del|Space<br><ins>L-Shift</ins>|Enter<br><ins>MO(4)</ins>| MO(8) | MO(8) |Enter<br><ins>MO(4)</ins>|Space<br><ins>R-Shift</ins>|Bspc|Esc|R-Ctrl|R-Alt|

- `l23` (t) + `l22` (s)
  - `MO(5)` **Layer 5: Neovim**
- `l34` (x) +`l33` (p) + `l32` (c)
  - `MO(6)` **Layer 6: Navigation**
- `r32` (m) +`r33` (.) + `r34` (-)
  - `MO(6)` **Layer 6: Navigation**

### Layer 4: Graphite-Symbols

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
||\{|\}|\[|\]|\^| ❌ | ❌ |%|#|<|>|\$||
||;|\||\&|0|:| ❌ | ❌ |@|1|\(|\)|=||
|L-Gui|6|7|8|9|+| ❌ | ❌ |\*|2|3|4|5|R-Gui|
|L-Alt|L-Ctrl|Tab|Bspc|Space<br><ins>L-Shift</ins>|Enter| MO(8) | MO(8) |Enter|Space<br><ins>R-Shift</ins>|Del|Esc|R-Ctrl|R-Alt|

### Layer 5: Neovim

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|||||||❌|❌|b||e|w|H||
|||||||❌|❌|h|j|k|l|M||
|||||||❌|❌|0|||$|L||
|||||||||||Esc||||

### Layer 6: Navigation

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
||F1|F2|F3|F4|F5| ❌ | ❌ |(mac) Help|Home|↑|End|Page Up||
||F6|F7|F8|F9|F10| ❌ | ❌ |CapsLock|←|↓|→|Page Down||
|L-Gui|F11||L-Shift||F12| ❌ | ❌ |||R-Shift|||R-Gui|
|L-Alt|L-Ctrl|Tab|Del|Space<br><ins>L-Shift</ins>|Enter| MO(8) | MO(8) |Enter|Space<br><ins>R-Shift</ins>|Bspc|Esc|R-Ctrl|R-Alt|

### Layer 7: System

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| | | | | | | ❌ | ❌ | BT 0 | BT 1 | BT 2 | BT 3 | BT 4 | BT Clear |
| | | | | | | ❌ | ❌ | | | | | | |
| | | | | | Bootloader | ❌ | ❌ | Bootloader | | | | | |
| | | | | | | MO(8) | MO(8) | | | | | |

#### 候補キー一覧（枠外メモ）

- **ZMK Studio Unlock (`&studio_unlock`)**: ZMK Studio によるキーマップのリアルタイム書き換えを許可するアンロック機能です。
- **System Reset (`&sys_reset`)**: マイコンを再起動（ソフトウェアリセット）します。
- **BLE Profile Select / Clear (`&bt BT_SEL <n>`, `&bt BT_CLR`)**: Bluetooth接続先デバイスの切り替えやペアリング情報の初期化を行います。
- **Output Selection (`&out OUT_BLE`, `&out OUT_USB`)**: USB有線接続とBluetooth無線接続の優先出力を切り替えます。

### Layer 8: Round-About

| 左端 | 左小指 | 左薬指 | 左中指 | 左人指 | 左中央 | 左親指 | 右親指 | 右中央 | 右人指 | 右中指 | 右薬指 | 右小指 | 右端 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| | | | TO(3) | TO(2) | TO(0) | ❌ | ❌ | TO(0) | TO(2) | TO(3) | | | |
| | | | | | | ❌ | ❌ | | | | | | |
| TO(7) | | | | | | ❌ | ❌ | | | | | | TO(7) |
| | | | | | | MO(8) | MO(8) | | | | | |

