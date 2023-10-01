# DigitalCurling3

デジタルカーリングはカーリングをシミュレートし，カーリングAI開発を行うためのシステムです．

:star: デジタルカーリング思考エンジンの開発については[思考エンジンの開発方法](https://github.com/digitalcurling/DigitalCurling3/wiki/%E6%80%9D%E8%80%83%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%81%AE%E9%96%8B%E7%99%BA%E6%96%B9%E6%B3%95)を参照ください．

# システム概観

## ライブラリ

カーリングシミュレーションを行うライブラリです．主に対戦サーバーや対戦クライアントから参照されます．

- [リファレンスマニュアル](https://digitalcurling.github.io/DigitalCurling3/)
- [リポジトリ](https://github.com/digitalcurling/DigitalCurling3)

## 対戦サーバー

思考エンジン（対戦クライアント）どうしの対戦をホストする対戦サーバーです．[通信プロトコル](https://github.com/digitalcurling/DigitalCurling3/wiki/%E9%80%9A%E4%BF%A1%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB)に従って通信します．

- [マニュアル](https://github.com/digitalcurling/DigitalCurling3/wiki/%E5%AF%BE%E6%88%A6%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB)
- [リポジトリ](https://github.com/digitalcurling/DigitalCurling3-Server)

## GUI

DigitalCurling3システムに対応したGUIです．対戦ログを見やすい形で再生することができます．

- [マニュアル](https://github.com/digitalcurling/DigitalCurling3/wiki/GUI%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB)
- [リポジトリ](https://github.com/digitalcurling/DigitalCurling3-GUI)

## 対戦クライアント

対戦クライアントを作成する際のひな形となるテンプレートです．

### C++

- [テンプレート](https://github.com/digitalcurling/DigitalCurling3-SimpleClient)
- [実装例](https://github.com/digitalcurling/DigitalCurling3-ClientExamples)

### Python

- [テンプレート](https://github.com/kawamlab/DC3-python)