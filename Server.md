# 対戦サーバー

ここでは思考エンジンどうしの戦いをホストする対戦サーバーについて説明します．

## ダウンロード

[リリースページ]()からダウンロードしてください．

ソースコードは[開発リポジトリ](https://github.com/digitalcurling/DigitalCurling3-Server)を参照ください．

## 対戦サーバー実行の流れ

対戦サーバーの実行は次に示す流れで行われます．

1. [コマンドライン引数](#コマンドライン引数)を読み込む
2. [コンフィグファイル](#コンフィグ)を読み込む
3. コンフィグをもとにTCP/IPサーバーを構築
4. 対戦 (通信の流れは[通信プロトコル](https://github.com/digitalcurling/DigitalCurling3/wiki/Protocol)参照)

また，対戦の内容は[対戦ログ](#対戦ログ)として書き出されます．

## コマンドライン引数

対戦サーバーが読み込むコマンドライン引数のフォーマットです．

Option | Description
-------|-------------
`-h` [`--help`] | ヘルプ
`-C` [`--config`] `arg` | コンフィグファイルのパスを指定します．デフォルトは `./config.json` です．
`--version` | バージョン情報
`-v` [`--verbose`] | 開発者向け．詳細なログを表示します．
`--debug` | 開発者向け．デバッグ用情報を表示します．

### 例

↓コマンドライン引数無しで実行すると，コンフィグファイルとして `./config.json` が読み込まれます．

```
$ digitalcurling3__server
```

↓コンフィグファイルを指定して実行

```
$ digitalcurling3__server --config path-to-config-file.json
```

## コンフィグ

サーバーが起動時に読み込む設定ファイルです．
大会で使用するレギュレーションについては[レギュレーション]()を参照ください．

- [コンフィグ仕様(v1.0)](https://github.com/digitalcurling/DigitalCurling3/wiki/ServerConfig(v1.0))

## 対戦ログ

対戦時にサーバーが出力するログファイルです．

- [対戦ログ仕様(v1.0)](https://github.com/digitalcurling/DigitalCurling3/wiki/ServerLog(v1.0))