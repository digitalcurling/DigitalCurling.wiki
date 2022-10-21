# 対戦サーバーログ(v1.0)

ログの種類を次の表に示します．

種類 | ファイル名 | 説明
-----|-----------|-----------
ゲームログ | `log/(時刻)_(ゲームID)/game.dcl2` | 対戦結果の再生用のログ．
ショットログ | `log/(時刻)_(ゲームID)/shot_eEEEsSS.json` | 各ショットの軌跡データ．ファイル名の`EEE`はエンド番号(`000`, `001`, ...)，`SS`はショット番号(`00`, `01`, ..., `15`)
サーバーログ | `log/server.log` | デバッグ用の詳細ログ．対戦ログ，軌跡ログのほかに行われた通信のログ，デバッグ用のログを含む．サーバー起動時に毎回リセットされる．



## ゲームログ

各行がログの各エントリで，改行を含まないJSONで表されます．
各行のJSONのフォーマットを次に示します．

Key | Type | Description
----|------|-----------------
`ver` | array | ログバージョン．
&nbsp;&nbsp;&nbsp;&nbsp;`0` | int | メジャーバージョン
&nbsp;&nbsp;&nbsp;&nbsp;`1` | int | マイナーバージョン
`tag` | string | ログ識別用のタグ．`"gam"`あるいは`"err"`(エラー時)．
`id` | int | ログID
`date_time` | string | 時刻
`thread` | int | スレッドID
`log` | object | ログ．`tag`が`"gam"`の場合: 内容は[通信プロトコル(v1.0)](https://github.com/digitalcurling/DigitalCurling3/wiki/Protocol(v1.0))の各メッセージに相当するもの加え，通信には用いていないログ専用のメッセージ(`cmd`が`"meta"`のメッセージ)を含む．`tag`が`"err"`の場合: エラーメッセージ

### ログの出力順

1. dc
2. meta spec
3. meta config
4. is_ready
5. ready_ok(2チーム分)
6. new_game
7. update
8. move
9. updateとmoveの繰り返し
10. (ゲーム終了後) game_over

### 通信用メッセージ

`cmd`が`"meta"`ではないメッセージ(通信に用いられたメッセージ)は次のように出力されます．

- dc，new_game，update，game_overは両方のクライアントに同じメッセージが送信されるが，この場合は1度のみ出力する．
- is_readyは`team`を`null`としたものを1回だけ出力する．
- dc_ok，ready_ok，moveはどちらのチームから送られたか識別するためにフィールド`team`が追加される(値は`"team0"`，`"team1"`のいずれか)．

### ログ用メッセージの詳細

- `cmd`は`"meta"`である．
- 識別用のフィールド`meta`を必ず含む．


#### spec

Key | Type | Description
----|------|-----------------
`cmd` | string | `"meta"`
`meta` | string | `"spec"`
`host_name` | string | コンピュータのホスト名．


#### config

Key | Type | Description
----|------|-----------------
`cmd` | string | `"meta"`
`meta` | string | `"config"`
`config` | object | 入力された試合設定．
`config_all` | object | 実際に使用された試合設定(シード値等が補完された詳細なデータ)．



## ショットログ

Key | Type | Description
----|------|-----------------
`ver` | array | ログバージョン．
&nbsp;&nbsp;&nbsp;&nbsp;`0` | int | メジャーバージョン
&nbsp;&nbsp;&nbsp;&nbsp;`1` | int | マイナーバージョン
`tag` | string | ログ識別用のタグ．ショットログの場合 `"sht"` のみ．
`id` | int | ログID
`date_time` | string | ログ出力時刻
`thread` | int | スレッドID
`log` | object | ログ本体
&nbsp;&nbsp;&nbsp;&nbsp;`game_id` | string | ゲームID
&nbsp;&nbsp;&nbsp;&nbsp;`game_date_time` | string | ゲーム開始日時
&nbsp;&nbsp;&nbsp;&nbsp;`end` | int | エンド番号
&nbsp;&nbsp;&nbsp;&nbsp;`shot` | int | ショット番号
&nbsp;&nbsp;&nbsp;&nbsp;`selected_move` | object | 思考エンジンが選択した行動．
&nbsp;&nbsp;&nbsp;&nbsp;`actual_move` | object | 実際に行われた行動．[Move](https://digitalcurling.github.io/DigitalCurling3/namespacedigitalcurling3.html#a7e2ebde6ccc97f4cbbd881d4d4ed53d4)に対応する．
&nbsp;&nbsp;&nbsp;&nbsp;`player_storage` | object | ショット直前のプレイヤー状態．[IPlayerStorage](https://digitalcurling.github.io/DigitalCurling3/classdigitalcurling3_1_1IPlayerStorage.html)に対応する．
&nbsp;&nbsp;&nbsp;&nbsp;`simulator_storage` | object | ショット直前のシミュレータ状態．[ISimulatorStorage](https://digitalcurling.github.io/DigitalCurling3/classdigitalcurling3_1_1ISimulatorStorage.html)に対応する．
&nbsp;&nbsp;&nbsp;&nbsp;`trajectory` | object | 軌跡．[通信プロトコル(v1.0)](https://github.com/digitalcurling/DigitalCurling3/wiki/Protocol(v1.0))のupdateメッセージの`last_move/trajectory`と同じ．



## サーバーログ

各行がログの各エントリで，改行を含まないJSONで表される．
各行のJSONのフォーマットを次に示す．

Key | Type | Description
----|------|-----------------
`ver` | array | ログバージョン．
&nbsp;&nbsp;&nbsp;&nbsp;`0` | int | メジャーバージョン
&nbsp;&nbsp;&nbsp;&nbsp;`1` | int | マイナーバージョン
`tag` | string | ログ識別用のタグ．`"trc"`(通信内容のトレース)，`"dbg"`(デバッグ用)，`"inf"`(標準出力されるインフォ)，`"gam"`(ゲームログ)，`"sht"`(ショットログ)，`"wrn"`(警告)，`"err"`(エラー)のいずれか．
`id` | int | ログID
`date_time` | string | 時刻
`thread` | int | スレッドID
`log` | any | ログ．内容は`tag`による．



