# SORAKADOプロトコル及びAO/AIの仕様

SORAKADOプロトコルはAOとAIを実現するための
ベースウェアとのやりとりに用いられるプロトコルである。
AOはシェル/右クリックメニューの、
AIはバルーンとインプットボックスを外部プログラムに委託するための仕様である。

## SORAKADOプロトコル

### SORAKADO Request/Response

便宜上、ベースウェアから送られてくるものを`Request`、
ベースウェアに送るものを`Response`としている。

- Request例

```
\x50\x00\x00\x00NOTIFY SORAKADO/0.1
Charset: UTF-8
Command: Surface
Argument0: 0
Argument1: 1

```

- Response例

```
\x33\x00\x00\x00SORAKADO/0.1 200 OK
Charset: UTF-8
Result: hoge

```

最初の4バイトはその後に続くRequest/Responseのバイト数(*null終端無し*)。
より正確には`uint32_t`とする。
なので、プログラムは次のようにリクエストを取得できる。

```c
uint32_t size = 0;
char buf[1024];
while (1) {
    if (fread(&size, sizeof(uint32_t), 1, stdin) == 0 || size == 0) {
        break;
    }
    fread(buf, sizeof(char), size, stdin);
    ...
}
```

メソッドは`NOTIFY`、`GET`の2つ。
意味は他プロトコルと一緒。

### Request

実装すべきヘッダーは次の通り。

- Charset

リクエストの文字コード。
省略時はUTF-8。

- Command

実行するコマンド。

- Argument\*

Commandの引数

### Response

実装すべきヘッダーは次の通り。

- Charset

リクエストと一緒。

- Result

`GET`されたときはこれをメインの戻り値として使う。

- Value\*

戻り値。Commandによって数は違う。


### 先頭4byteの意味

他プロトコルと違いリクエスト/レスポンスの終端がわからないので導入した。
(HTTPで言うレスポンス本体部分を考慮した場合。)

### ValueNヘッダ

`GET`で値を複数返したい場合、`Result`ヘッダの他に`Value*`ヘッダ(`*`は数字)を用いても良い。

### Windows

Windowsでは標準入出力がCRLF→LFの変換を行っていしまいサイズにズレが生じるので
`_setmode(fileno, _O_BINARY)`を指定する必要がある。

## AO

SHIORIのシェルバージョン。

### 目的

現状、シェルの描画処理はベースウェアに委ねられている。
そこの処理を切り離すことで、3DCGなシェルが描画できたり、
他なんか面白いことが出来たらいいな、という目論見。

### 前例との差異

Uka3Dなんかはあるが、それだと3Dの描画用の処理を
辞書に書く必要がある。
AOでは、例えば`\s[0]`で自然にサーフェスの変更が出来るようになる。予定。

### 概要

AOではベースウェア-dll間ではなく、ベースウェア-exe間で
SSTPプロトコルのようなものをやりとりする。
exeになったのは次の2つの理由による。

- 使用するライブラリによっては初期化/終了処理が必要

GLFWを例にあげると、

1. ライブラリAで初期化処理
2. ライブラリBで初期化処理(!?)

となって動作がおかしくなりそう。
仮に初期化は大丈夫でも終了処理で確実におかしくなる。

- 描画処理に問題がある

ベースウェアから呼ばれたときしか
ウィンドウの操作が出来ないので、描画処理を行うには
都度ベースウェアからよんでもらわなければならない。
マルチスレッドにすれば解決するが、
描画ライブラリがマルチスレッドに対応しているとは限らないので微妙。

### 対応の仕方

shellのdescript.txtに

```
ao,${AO}
```

を記述する。
${AO}は実行ファイル名の`shell/master`からの相対パス。
同じディレクトリなら実行ファイル名だけで良い。
SHIORIなんかと同じ。

### 実装すべきもの

- シェルの描画
- 右クリックメニュー
- 標準入出力でのベースウェアとのやりとり
- DirectSSTPを使ったベースウェアとのやりとり

### マルチスレッド

exeは、ベースウェアからの通知を受け取るスレッド、
描画を行う(メイン)スレッド、ベースウェアへ通知するスレッドの3つあるのが望ましい。

## 起動から終了までの流れ

- Initialize
- BasewareVersion
- Endpoint
// ここまでは最初の1回しか送られてこない
- ConfigurationChangedやSetSurfaceIDなど
...
- \x00\x00\x00\x00 or (close connection)

Endpointまでに初期化処理を、(close connection)の後で終了処理を行い、
プログラムは終了すべきである。

## 用語説明

- AO

AOプロトコルに準拠したプログラム。

- side

キャラクターID。値は数値で、`0`(sakura)、`1`(kero)、`2`、`3`…のいずれか。

## baseware -> AO

ベースウェアからAOへは標準入出力でAOプロトコルを用いてやりとりを行う。

### 一覧

#### Initialize (NOTIFY)

- Argument0: シェルフォルダのフルパス(例:`/path/to/ghost_dir/shell/master/`)
- Argument1: この通信におけるクライアントの役割(現在は`AO`か`AI`のどちらかの文字列、AOなのでもちろん`AO`が送られてくる)

文字コードは`UTF-8`固定。
最後は必ずディレクトリセパレータ`/`で終わっている。

ここでsurface.txt相当のファイルを読み込む等の初期化処理を行うことが期待される。

#### BasewareVersion (NOTIFY)

ベースウェアの情報。これを使って処理を分岐する感じ？

- Argument0: ベースウェアの名前
- Argument1: ベースウェアのバージョン

#### Endpoint (NOTIFY)

AO -> basewareのイベント送信のために必要な情報を送るイベント。

- Argument0: DirectSSTPを送るべき... hwnd(SSP) / UnixSocketのパス(ninix)
- Argument1: AO経由の送信であることを示すユニークな任意の文字列。SSTPを送るときに`Ao: ${id}`とすることで専用の動作をする

#### ConfigurationChanged

必要なタイミングでシェル倍率やメニューフォントなどの設定値が送られてくる。
*設定が変わるとは限らない*。

- ArgumentN: key,value

```
Argument0: font,Unifont
Argument1: font_size,12
Argument2: scale,200
```

#### SetSurfaceID (NOTIFY)

ベースウェアが`\s[ID]`を解釈した時に呼ばれる。

- Argument0: side
- Argument1: サーフェスID(`\s[ID]`のID)

#### InvokeAnimation (NOTIFY)

ベースウェアが`\i[ID]`や`\![anim,*]`を解釈した時に呼ばれる

- Argument0: side
- Argument1: アニメーションID(`\i[ID]`のID)
- Argument2: `start`/`pause`/`resume`/`clear`/`offset`のいずれか
- Argument3: x(`offset`のみ)
- Argument4: y(`offset`のみ)

#### GetActiveAnimationList (GET)

- Argument0: currentghost.scope(ID).animation.numのIDに対応したside

- Result: currentghost.scope(ID).animation.numの戻り値と同じ文字列

#### Bind (NOTIFY)

ベースウェアが`\![bind,*,*,*]`を解釈した時に呼ばれる。

- Argument0: side
- Argument1: カテゴリ名
- Argument2: パーツ名
- Argument3: true/false (ON/OFFを逆にする場合でも省略不可)

#### OnScriptBegin (NOTIFY)

スクリプトの再生を始める時に呼ばれる。
通常のスクリプトの他、`\C`で続きを再生するときにも呼ばれる。

#### OnScriptEnd (NOTIFY)

スクリプトの再生を終える時に呼ばれる。
`yen-e`なアニメーションを再生するのに使うと良い。

#### OnScopeChange

- Argument0: side

#### Raise (NOTIFY)

- Argument0: side

#### Move (NOTIFY)

`\![move]`や`\![moveasync]`などを解釈した時に呼ばれる。

- Argument0: side
- Argument1: `sync`/`async`/`cancel`のいずれか
- Argument2: 移動元から移動先への相対X座標
- Argument3: 移動元から移動先への相対Y座標
- Argument4: 移動に掛ける時間(ms)、0なら即時
- Argument5: base
- Argument6: base_offset
- Argument7: move_offset
- Argument8-: options 

#### NotifyMenuInfo

- Argument0: 表示するべきメニューの情報のJSON文字列(1行)

JSON文字列の仕様は以下の通り。

1メニューアイテムは以下の情報を持つ。
```json
{
    "type": Type(must),
    "caption": Caption(must),
    "list": List(optional),
    "valid": Boolean(optional),
    "state": Boolean(optional),
}
```

- Type: そのメニューアイテムの振る舞い。`submenu`(子メニューアイテムを持つ)、`site`(recommend/portalなsite)、`change`、`summon`、`balloon`、`shell`、`dressup`、etc...

dressupはベースウェア側は子メニューアイテムを生成せず、AO側で子メニューアイテムを生成する。

これ以外のものについては現状一個一個Typeを定義(設定、ベースウェア情報、終了、全て終了、など)しているが、別の方式にしたほうが良いかもしれない。

- Caption: メニューアイテムに表示したい文字列。

- List: Type = submenuの時の子メニューアイテムのリスト。

- Boolean: true/false。`valid`はそのメニューアイテムがclickableかどうか。`state`はチェックボックスにレ点が入っているかどうか。

### AO -> baseware

AOからベースウェアはDirectSSTPを用いてやりとりする。

OnFirstBoot→OnBootやOnMouseUp→OnMouseClickのように、
イベントが204を返したら次のイベントを送る、という処理のために
ベースウェアはNOTIFYなイベントに対しては
再生したスクリプトを返すべきである。

また、EXECUTEに関しては可能な限り即時returnすべきである。

#### Aoヘッダー

ベースウェアは送られてきたリクエストが
AOからのものであることを確認するために、Aoヘッダーを利用しても良い。
Aoヘッダーの内容は、前述したEndpointのArgument1でAOに渡した
任意のユニークな文字列とする。

#### マウス/キーボード関連のイベント群

OnMouseClickやOnKeyPress相当の処理 -> そのままDirectSSTPで。

### 一覧

#### QueryMenu (EXECUTE)

右クリックのOnMouseClickが204だったときに発火させるべき。
ただし、ベースウェアが↑のイベントが204の時に右クリックメニューを表示させるなら必要ない。

- Reference0: side

#### UpdateMonitorRect (EXECUTE)

ベースウェアに現在のシェルが所属するモニターの位置情報を返す。
この情報によってバルーンの位置の補正の仕方が変わってくる。

- Reference0: side
- Reference1: x
- Reference2: y
- Reference3: w
- Reference4: h

#### UpdateSurfaceRect (EXECUTE)

ベースウェアにシェルの位置とサイズを通知する。
バルーンの描画位置を決めることを目的として送る。

- Reference0: side
- Reference1: x
- Reference2: y
- Reference3: w
- Reference4: h

#### ResetBalloonPosition (EXECUTE)

バルーンの位置を補正する。
サーフェスの位置が変わったら逐次送るべき。

- Reference0: side

#### AppendError (EXECUTE)

ベースウェアに何らかのInfo/Warn/Errorが起きたことを報告する。

- Reference0: エラー内容

#### GetDescript (EXECUTE)

sakura.nameやkero.name等のghost/masterのdescript.txtに書かれている情報を取得する。
ウィンドウタイトルを決定したりするのに使う。

- Reference0: key

#### ChangeGhostやChangeBalloon、SummonGhostなど

メニューをクリックされた時用。名前については現状定義しているものの、NotifyMenuInfoで
任意の名前を使用できるように変えるかもしれない(=ベースウェア共通の名前にしなくても良くする)。*stub*

## AI

SHIORIのバルーン版。
基本的なことはAOと一緒。

### 目的

### 対応の仕方

balloonのdescript.txtに

```
ai,${AI}
```

を記述する。
${AI}は実行ファイル名の`balloon/balloon_name`からの相対パス。
同じディレクトリなら実行ファイル名だけで良い。
SHIORIなんかと同じ。

### 実装すべきもの

- バルーンの描画
- 各種インプットボックス
- 標準入出力でのベースウェアとのやりとり
- DirectSSTPを使ったベースウェアとのやりとり

### マルチスレッド

exeは、ベースウェアからの通知を受け取るスレッド、
描画を行う(メイン)スレッド、ベースウェアへ通知するスレッドの3つあるのが望ましい。

## 起動から終了までの流れ

- Initialize
- BasewareVersion
- Endpoint
// ここまでは最初の1回しか送られてこない
- ConfigurationChangedやSetBalloonIDなど
...
- \x00\x00\x00\x00 or (close connection)

Endpointまでに初期化処理を、(close connection)の後で終了処理を行い、
プログラムは終了すべきである。

## 用語説明

- AI

AIプロトコルに準拠したプログラム。

- side

キャラクターID。値は数値で、`0`(sakura)、`1`(kero)、`2`、`3`…のいずれか。

## baseware -> AI

ベースウェアからAIへは標準入出力でAIプロトコルを用いてやりとりを行う。

### 一覧

#### Initialize (NOTIFY)

- Argument0: バルーンフォルダのフルパス(例:`/path/to/ghost_dir/shell/master/`)
- Argument1: この通信におけるクライアントの役割(現在は`AO`か`AI`のどちらかの文字列、AIなのでもちろん`AI`が送られてくる)

文字コードは`UTF-8`固定。
最後は必ずディレクトリセパレータ`/`で終わっている。

#### BasewareVersion (NOTIFY)

ベースウェアの情報。これを使って処理を分岐する感じ？

- Argument0: ベースウェアの名前
- Argument1: ベースウェアのバージョン

#### Endpoint (NOTIFY)

AI -> basewareのイベント送信のために必要な情報を送るイベント。

- Argument0: DirectSSTPを送るべき... hwnd(SSP) / UnixSocketのパス(ninix)
- Argument1: AI経由の送信であることを示す任意の文字列。SSTPを送るときに`Ai: ${id}`とすることで専用の動作をする

#### ConfigurationChanged

必要なタイミングでシェル倍率やメニューフォントなどの設定値が送られてくる。
*設定が変わるとは限らない*。

- ArgumentN: key,value

例:

```
Argument0: font,Unifont
Argument1: font_size,12
Argument2: scale,200
```

#### Create

- Argument0: side

#### Show

- Argument0: side

#### SetBalloonID

- Argument0: side
- Argument1: id

#### ResetBalloonID

- Argument0: side

#### SetPosition

- Argument0: side
- Argument1: 現在所属しているモニタからの相対x座標
- Argument2: 現在所属しているモニタからの相対y座標
- Argument3: モニタのx座標
- Argument4: モニタのy座標

わざわざモニタの座標が別で送られてくるのはLinuxでの問題によるもの。
詳しくは省くが、AOはXWayland、AIはWayland、という場合に対応できるようにしている。

#### SetDirection

- Argument0: side
- Argument1: direction 1(シェルの右側)/0(シェルの左側)

#### AppendText

- Argument0: side
- Argument1: text

#### AppendImage

- Argument0: side
- Argument1: path/others

*stub*

#### AppendLinkBegin

- Argument0: side
- Argument1: anchor true / false
- Argument2: id
- Argument3-: Reference

#### AppendLinkEnd

- Argument0: side

#### SetCursorPosition

- Argument0: side
- Argument1: axis
- Argument2: value
- Argument3: absolute true / false
- Argument4: unit (`px` / `em` / `lh`)

#### NewLine

- Argument0: side

#### Hide

- Argument0: side

#### HideAll

#### ClearText

- Argument0: side

#### ClearTextAll

#### OpenInputBox

- Argument0: イベント名

#### OpenScriptInputBox

スクリプト入力のインプットボックスを開く

#### OnScriptBegin (NOTIFY)

スクリプトの再生を始める時に呼ばれる。

#### OnScriptEnd (NOTIFY)

スクリプトの再生を終える時に呼ばれる。

#### OnScopeChange

- Argument0: side

### AI -> baseware

#### Aiヘッダー

ベースウェアは送られてきたリクエストが
AIからのものであることを確認するために、Aiヘッダーを利用しても良い。
Aiヘッダーの内容は、前述したEndpointのArgument1でAIに渡した
任意のユニークな文字列とする。

#### マウス/キーボード関連のイベント群

OnChoiceEnterやOnChoiceSelectなどはそのまま送る。
バルーンがインプットフォーカスを奪ってしまうことを考えて
OnKeyPressも送る必要があるかもしれない。

### 一覧

#### UpdateBalloonRect

#### ResetBalloonPosition

バルーンの位置を補正する。
UpdateBalloonRectを送った後に送るべき。

- Reference0: side

#### UpdateBalloonOffset

#### NotifyBalloonClick

`\x`の時にバルーンをクリックされた事をベースウェアへ通知する

#### RaiseSurface

キャラクターが喋り始めたときにサーフェスを前面に持ってくるのに使用

#### AppendError (EXECUTE)

ベースウェアに何らかのInfo/Warn/Errorが起きたことを報告する。

- Reference0: エラー内容

## 既知の問題

- 仕様がninix依存

他のベースウェアがどう実装されているか知らないので、
ninixの処理をベースに仕様が作られている。
一応BasewareVersionを送ることで解決できると思っているが
実際のところは謎。

## FAQ

- ベースウェアの対応が面倒じゃない？

既存の描画処理はそのままで、例えばshell/master/descript.txtに
`ao,ao.exe`のような記述があった場合に
描画処理をexeに任せる感じで。
ninix以外のベースウェアで実現出来るかは分からん。

- セキュリティ的に大丈夫？

全然わからん。

- 俺も作ってみたい！

[AOのリファレンス実装](https://github.com/Tatakinov/ao_builtin)
[AIのリファレンス実装](https://github.com/Tatakinov/ai_builtin)
[上記をまとめたもの](https://github.com/Tatakinov/sorakado_builtin)
[VRMを表示できるAO](https://github.com/Tatakinov/sorakado_3d)

が参考に…なるかなあ。
