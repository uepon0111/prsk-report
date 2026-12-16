# 01. 譜面データの変換方法（SUS → 内部譜面モデル）

出典: [uepon0111/prsk-score-viewer](https://github.com/uepon0111/prsk-score-viewer)
HEAD `c27ea23e07c55f3322eeecde19f69ce04bba4c5d` の `js/sus.js` / `js/drawdata.js` /
`js/main.js`。行番号はこのコミットのもの。

この文書の役割は、運指判断の**入力**を一意に定めることである。
「譜面のどこに・いつ・何のノーツがあるか」がこの変換で確定し、
運指ルール（02）はこの内部モデルだけを見て判断する。

## 1. 全体像

```
SUS テキスト
  │  parseSUS()            js/sus.js:37
  ▼
Score { notes, holdNotes, tempos, hiSpeeds, seVolumes, events,
        maxTick, musicOffset, ticksPerBeat, barGridTicks }
  │  accumulateDuration(tick, tempos)   js/sus.js:509
  ▼
各ノーツの実時間（秒）＋ レーン位置（lane / width / 中心座標）
```

- SUS の取得元（`js/main.js:199-215`）: 曲ID・難易度から
  unipjsk CDN → sekai.best → pjsekai.moe の順に試行する。
  ローカルファイル・貼り付けの SUS も同じ `parseSUS` を通る。
- 変換は描画用だが、運指に必要な情報（時刻・位置・種別・ロングの接続）は
  すべてこの `Score` に含まれている。逆に、描画専用の情報
  （ハイスピード・速度比・SE音量）は運指判断では使わない（§8）。

## 2. 時間軸：tick

### 2.1 小節と tick の割り当て

- 基準は **TPB = 480 tick / 拍**（`js/sus.js:16`）。
  `#REQUEST "ticks_per_beat N"` があれば小節レイアウト計算の
  `ticksPerBeat` だけが変わる（後述の注意点あり）。
- 小節の拍数は `#xxx02: <拍数>` で指定され、指定がなければ
  前の小節の拍数を引き継ぐ（初期値 4拍）。（`js/sus.js:110-115`）
- 小節 `b` の開始 tick:
  `barStart[b] = barStart[b-1] + round(barBeats[b-1] * ticksPerBeat)`
- ノーツ行のデータは2文字1セルで、小節内を等分する。
  セル位置 `i / セル数`（= progress）から
  `tick = barStart[bar] + round(progress * barBeats[bar] * ticksPerBeat)`
  （`js/sus.js:116-117, 455`）

### 2.2 BPM と実時間（秒）

- `#BPMxx: <値>` で BPM テーブルを定義し、`#xxx08:` 行のセルが
  その小節内の位置で BPM 変化を指示する（`js/sus.js:52-55, 85-88, 128-139`）。
- 先頭に BPM がなければ、最初の BPM（無ければ 120）を tick 0 に置く。
- tick → 秒は BPM 区間ごとに積算する（`accumulateDuration`, `js/sus.js:509-521`）:

  ```
  秒(tick) = Σ 区間内tick数 × 60 / (その区間のBPM × 480)
  ```

- **運指で使う時間間隔は必ずこの実時間（秒）で測る。**
  tick 差だけでは BPM 変化をまたぐ間隔を誤る。

### 2.3 注意点（実装上の前提）

- 秒換算は常に TPB=480 で行われ、`ticks_per_beat` の指定は
  秒換算には反映されない。`ticks_per_beat` が 480 以外の SUS では
  小節レイアウトと秒換算が食い違う可能性がある。実譜面は 480 前提とみなす。
- `#WAVEOFFSET` は音源とのオフセット（秒）で、ノーツ同士の間隔には影響しない。

## 3. 空間軸：レーンと幅

- SUS のレーン文字は 36進1文字（`0-9a-z`, a=10）。
  プレイレーンは SUS の `2`〜`d`（=2〜13）で、内部レーンは
  **`lane = SUS値 − 2`（0〜11）**（`js/sus.js:25-31`）。
  - `0` → スキルレーン、`e` → 特殊、`f` → フィーバーレーン（§7）
- セルの2文字目が **幅 width**（36進、1以上）。ノーツは
  内部レーン `lane` から `lane + width − 1` までを占める。
  `lane < 0`、`width < 1`、`lane + width > 12` の単独タップは捨てられる
  （`js/sus.js:245`）。
- 中心座標（描画・距離計算用、`js/drawdata.js:9-10`）:

  ```
  left   = lane − 6            （−6 〜 +5）
  center = left + width / 2    （−6 〜 +6、0 が画面中央）
  ```

  運指で「指の移動距離」を測るときは、この center（または left/right の
  区間）を使うと一意に定まる。どの代表点を使うかは運指ルール側で決める。

## 4. ノーツ種別のデコード

行ヘッダは `#<小節3桁><種別>` 形式。種別の先頭文字（laneType）で分岐する。

### 4.1 タップ系（laneType=1、ロング番号なし）`js/sus.js:466-478`

セルの1文字目（code）が種別、2文字目が幅。

| code | 種別 | 内部表現 |
|---|---|---|
| 1 | 通常タップ | `cat:'normal'` |
| 2 | クリティカルタップ | `cat:'normal', critical:true` |
| 3 | フリック | `cat:'flick', flick:'default'` |
| 4 | ダメージ（スキル判定外の装飾？要確認） | `cat:'damage'` |
| 5 | トレース（フリクション） | `cat:'friction'` |
| 6 | クリティカルトレース | `cat:'friction', critical:true` |
| 7 | 隠しトレース | `cat:'frictionHide'`（ヘッド非表示） |
| 8 | クリティカル隠しトレース | `cat:'frictionHide', critical:true` |

### 4.2 方向チャンネル（laneType=5、ロング番号なし）`js/sus.js:480-488`

同じ tick・レーン・幅のノーツに属性を付けるための行。

| code | 意味 | 内部表現 |
|---|---|---|
| 1 | フリック（上） | `flick:'default'` |
| 2 | EaseIn（ロング帯の曲がり方） | `ease:'easeIn'` |
| 3 | 左フリック | `flick:'left'` |
| 4 | 右フリック | `flick:'right'` |
| 5, 6 | EaseOut | `ease:'easeOut'` |

### 4.3 ロング（スライド）（laneType=3、ロング番号あり）`js/sus.js:489-496`

ヘッダ6文字目がロング番号（longNo）。同じ longNo のセルが1本のロングを成す。

| code | 意味 | 内部表現 |
|---|---|---|
| 1 | 開始 | `cat:'start'` |
| 2 | 終了 | `cat:'end'` |
| 3 | 中継（可視） | `cat:'mid'` |
| 5 | 中継（不可視） | `cat:'midHidden'` |

### 4.4 ガイド帯（laneType=9、ロング番号あり）`js/sus.js:497-504`

コード体系はロングと同じ（1=開始 / 2=終了 / 3=中継 / 5=不可視中継）だが、
ガイド帯自体はノーツ本体を持たない（§6.3）。

## 5. 属性の継承（マージ規則）

SUS では「ロングの開始点がクリティカルである」といった属性が、
同じ位置に重ねて書かれたタップ行・方向行で表現される。
変換ではこれらを1つのノーツに畳み込む。運指判断では
**畳み込み後のノーツだけ**を見ればよい。

- 継承が起きるのは **tick・lane・width がすべて一致** する
  タップ/方向セルとロング/ガイドセルの間だけ（`js/sus.js:204-228`）。
  幅が違うタップは別ノーツとして残る。
- 帰属は排他的：同じスロットのタップ/方向セルは、ファイル順で
  **最初に現れた**ロング/ガイドセルにだけ帰属する（`js/sus.js:191-203`）。
  ガイドの開始点が本物のロング開始点と重なっても、属性を奪わないため。
- ロング/ガイドに吸収されたタップは単独ノーツとして出てこない
  （`js/sus.js:230-243`）。
- 継承される属性: `critical`、トレース性（`friction`、code 5/6 のみ）、
  隠しヘッド（`hideBase`、code 7/8）、フリック方向、イージング。
- ロング終端の属性（`js/sus.js:284-301`）:
  - `critical` = 終端自身の継承 **または** 開始点の critical（伝播する）
  - `friction`（トレース終端）= 終端自身の継承のみ（開始点からは伝播しない）
  - フリック = 終端自身の継承のみ
- 中継点は開始点の `critical` を引き継ぐ（`js/sus.js:303-310`）。
- 完全な重複セル（同一 kind/tick/lane/width/種別…）は1つに潰される
  （`js/sus.js:152-160`）。

## 6. 内部モデル（Score）

### 6.1 Note

```
Note = { id, type, tick, lane, width,
         critical, friction, hideBase, damage?,
         flick: 'none'|'default'|'left'|'right',
         parentID, speedRatio, deco?, dirOnly? }
type = 'tap' | 'hold'（ロング開始）| 'holdMid'（中継）| 'holdEnd'（終端）
```

（`js/sus.js:11-13` のコメント＋各生成箇所）

### 6.2 HoldNote（ロング1本）

```
HoldNote = { start: {id, ease},
             steps: [{id, type:'normal'|'hidden', ease, passthrough, hideTick}],
             end: id,
             startType: 'normal'|'hidden'|'guide',
             endType:   'normal'|'guide' }
```

（`js/sus.js:14-15, 311-317`）

- チェーンは longNo ごとに tick 順に並べ、start → mid… → end で閉じる。
  閉じていないロング（end 欠落）は終端＝開始点として生成され、
  `validateScore` が「壊れた譜面」として弾く（`js/sus.js:554-567`）。
- 孤立した end（開始点がない）はタップとして救済される（`js/sus.js:359-369`）。
- `passthrough`: 中継点にタップが重なり方向指定がない場合、その中継点は
  帯の折れ点ではなく通過点として扱われ、ダイヤは補間位置に描かれる
  （`js/sus.js:338-352`、描画側 `js/drawdata.js:57-99`）。
  **運指上、その中継点を「押さえるべき位置」とみなすかは要確認**（02 の未確定リスト）。
- 帯の中心位置は開始・中継・終端の center をイージング
  （linear / easeIn: t² / easeOut: 1−(1−t)²）で補間したもの
  （`js/drawdata.js:14-18, 65-77`）。ロングを押さえ続ける指の
  移動軌跡はこれで一意に定まる。

### 6.3 ガイド帯と装飾タップ

- ガイド帯自体はノーツ本体を生成しない。ガイド上に重なったタップだけが
  単独ノーツ（`deco:true`）として出てくる。ただし同じスロットを
  本物のロングが主張している場合はそちらに帰属する。
  隠しトレース（code 7/8）はガイド上ではノーツにならない。
  （`js/sus.js:374-401`）
- どこにも帰属しない方向セルはフリックノーツとして生成される
  （`js/sus.js:402-412`）。
- `damage` ノーツと `deco` ノーツはコンボに数えられない
  （`js/drawdata.js:195, 222, 239` の `combo: !note.deco && !note.damage`）。
  **運指で「押すべきノーツ」に含めるかは要確認**（02 の未確定リスト）。

### 6.4 判定イベント（参考）

`calculateHitEvents`（`js/drawdata.js:175-259`）が生成するイベント列は
「いつ何を叩くか」の近似モデルとして参考になる。

- 通常のロング開始・終端、タップ、中継（可視のみ）がイベントになる。
- 隠し開始（`startType:'hidden'`）・ガイド開始/終端はイベントにならない。
- ロング中は 1/8 小節グリッドで自動ティックが入る（押さえ続けるだけでよい）。

ただしこれは SE・スコア用のモデルであり、運指上の「操作要求」と
完全には一致しない可能性がある。操作要求の定義は運指ルール側で確定させる。

## 7. ノーツ以外のイベント

- スキル: レーン `0`、laneType=1 のセル → `{tick, type:'skill'}`
- フィーバー: レーン `f`、laneType=1、code 1 → `feverBegin`、code 2以上 → `feverStart`

（`js/sus.js:459-465`）運指には直接関係しない。

## 8. 運指で使わない情報（描画専用）

以下は見た目・音のためだけの情報で、運指判断の入力には含めない。

- ハイスピード `#TIL00`（`hiSpeeds`）と scaled time
  （`accumulateScaledDuration`, `js/sus.js:522-536`）— ノーツの流れる速さ。
- ノーツごとの速度比 `speedRatio`（セルに `,比率` が付く形式、
  `js/sus.js:431-447`）— 表示時間の倍率。
- SE 音量 `#VOL00`（`seVolumes`）。
- スプライト・投影・z オーダー等の描画パラメータ全般。

## 9. 運指入力としての要約

運指アルゴリズムへの入力は、次に正規化できる。

```
入力 = ノーツ列（tick 昇順）
  各ノーツ: { 時刻[秒], lane, width, center, type,
              critical, friction, hideBase, damage, deco,
              flick方向, 所属ロングID（あれば）, ロング内の役割 }
  ＋ ロング列: { 開始時刻・位置, 中継点列（時刻・位置・可視/不可視・passthrough）,
                 終端時刻・位置, startType, endType, イージング }
```

この正規化さえ固定すれば、残る問題は純粋に
「各ノーツ（とロングの押さえ）にどの指を割り当てるか」だけになる。
その判断規則を 02 に蓄積していく。
