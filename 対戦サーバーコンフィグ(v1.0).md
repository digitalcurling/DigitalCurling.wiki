# 対戦サーバーコンフィグ(v1.0)

コンフィグファイルのフォーマットは **JSON with Comments (コメント付きJSON)** です．

Key | Type | Description
----|------|------------
`server` | object | サーバーに関する設定を格納します．
&nbsp;&nbsp;&nbsp;&nbsp;`port` | object | 開くポート番号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team0`<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team1` | int | 各チームが接続するポート．
&nbsp;&nbsp;&nbsp;&nbsp;`timeout_dc_ok` | float | dcからdc_ok返答までの制限時間(秒)
&nbsp;&nbsp;&nbsp;&nbsp;`send_trajectory` | bool | updateメッセージに軌跡データ(`last_move/trajectory`)を含める場合`true`．
&nbsp;&nbsp;&nbsp;&nbsp;`steps_per_trajectory_frame` | int | updateメッセージ内の軌跡のサンプル間隔．通信およびログデータ量削減のため，updateメッセージ内の軌跡(ログに残す軌跡)は内部のシミュレーションステップから一定間隔でサンプリングしたものになっています．例えばこの値を100とすると，updateメッセージ内の軌跡は100ステップに1回だけ記録されます(シミュレータのフレームレートが0.001second/frameの場合，updateメッセージ内の軌跡のフレームレートは0.1 second/frameになります)．
`game` | object | 試合設定
&nbsp;&nbsp;&nbsp;&nbsp;`rule` | string | ゲームルール．現在は通常ルールに相当する`"normal"`のみ．
&nbsp;&nbsp;&nbsp;&nbsp;`setting` | object | 試合設定．[GameSetting](https://digitalcurling.github.io/DigitalCurling3/structdigitalcurling3_1_1GameSetting.html) に対応します．
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`max_end` | int | 試合のエンド数(延長戦を含まない)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sheet_width` | float | アイスシートの横幅(狭いほうの幅)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`five_rock_rule` | bool | ファイブロックルールを適用するなら`true`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`thinking_time` | object | 延長戦を含まない思考時間(秒)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team0`<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team1` | float | 各チームの思考時間(秒)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`extra_end_thinking_time` | object | 延長戦の1エンド毎の思考時間(秒)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team0`<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team1` | float | 各チームの延長戦の思考時間(秒)
&nbsp;&nbsp;&nbsp;&nbsp;`simulator` | object | 物理シミュレータの設定．[ISimulatorFactory](https://digitalcurling.github.io/DigitalCurling3/classdigitalcurling3_1_1ISimulatorFactory.html) に対応します．詳細は[物理シミュレータ設定](https://digitalcurling.github.io/DigitalCurling3/md_simulators.html)を参照してください．
&nbsp;&nbsp;&nbsp;&nbsp;`players` | object | プレイヤーの設定
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team0`<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`team1` | array | 各チームのプレイヤー．各4人．
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`0` , ... , `3` | object | 各プレイヤーの設定．[IPlayerFactory](https://digitalcurling.github.io/DigitalCurling3/classdigitalcurling3_1_1IPlayerFactory.html)に対応します．詳細は[プレイヤー設定](https://digitalcurling.github.io/DigitalCurling3/md_players.html)を参照してください．
`game_is_ready` | object | 通信プロトコルのis_readyメッセージ内の`game`フィールドは基本的にこのコンフィグ内の`game`と同じものになります．したがって，このコンフィグ内の`game`にシミュレータのシード値といったクライアントに伏せておきたいデータを指定すると，そのようなデータもis_readyメッセージでクライアントに送信されてしまいます．この設定項目はそれを防ぐために存在します．この項目を記述した場合，is_readyメッセージ内の`game`フィールドはこの項目の値で置き換わります(試合自体はこのコンフィグの`game`フィールドに則って進行します)．これによって，クライアントに伏せておきたいデータを守ることができます．`game_is_ready`と`game_is_ready_patch`は省略可能ですが，記述する場合はどちらか一方しか指定できません．
`game_is_ready_patch` | object | この項目のフォーマットは[JSON Patch](http://jsonpatch.com/)に従います．この設定項目が存在する理由は`game_is_ready`と同じです．`game_is_ready`では試合設定全体を書く必要がありますが，こちらはJSON Patchを使用することで，部分的に書き換えることができます．具体的には，is_readyメッセージ内の`game`フィールドはこのコンフィグ内の`game`にこの設定項目のJSON Patchが適用されたものになります(試合自体はこのコンフィグの`game`フィールドに則って進行します)．`game_is_ready`と`game_is_ready_patch`は省略可能ですが，記述する場合はどちらか一方しか指定できません．

## 例

```jsonc
// コンフィグファイルにはコメント(// または /* */ 形式)を含めることができます．
{
    "server": {
        "port": { "team0": 10000, "team1": 10001 },
        "timeout_dc_ok": 10.0,
        "send_trajectory": true,
        "steps_per_trajectory_frame": 100
    },
    "game": {
        "rule": "normal",
        "setting": {
            "max_end": 10,
            "sheet_width": 4.75,
            "five_rock_rule": true,
            "thinking_time": {
                "team0": 219,
                "team1": 219
            },
            "extra_end_thinking_time": {
                "team0": 21.9,
                "team1": 21.9
            }
        },
        "simulator": {
            "type": "fcv1",
            "seconds_per_frame": 0.001
        },
        "players": {
            "team0": [
                { // player 0
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                },
                { // player 1
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                },
                { // player 2
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                },
                { // player 3
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                }
            ],
            "team1": [
                { // player 0
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                },
                { // player 1
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                },
                { // player 2
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                },
                { // player 3
                    "type": "normal_dist",
                    "max_speed": 4.0,
                    "stddev_speed": 0.0076,
                    "stddev_angle": 0.0018,
                    "seed": null // null の場合シード値はランダムに自動設定されます
                }
            ]
        }
    }
    // "game_is_ready_patch": [
    //     { "op": "replace", "path": "/players/team0/0/seed", "value": null },
    //     { "op": "replace", "path": "/players/team0/1/seed", "value": null },
    //     { "op": "replace", "path": "/players/team0/2/seed", "value": null },
    //     { "op": "replace", "path": "/players/team0/3/seed", "value": null },
    //     { "op": "replace", "path": "/players/team1/0/seed", "value": null },
    //     { "op": "replace", "path": "/players/team1/1/seed", "value": null },
    //     { "op": "replace", "path": "/players/team1/2/seed", "value": null },
    //     { "op": "replace", "path": "/players/team1/3/seed", "value": null }
    // ],
    // "game_is_ready": {}
}
```

