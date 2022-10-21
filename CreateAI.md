# 思考エンジンの作成方法

⚠️ このページは執筆中です．

思考エンジンは[通信プロトコル](https://github.com/digitalcurling/DigitalCurling3/wiki/Protocol)に従って対戦サーバーとTCP/IP通信を行うならばどのような方法で作っても大丈夫です．
しかし，ゼロから作るとなるとTCP/IPのクライアントを作る必要があり，カーリング思考エンジンの本質とは遠いことを多く行う必要があります．
そこで，思考エンジンのテンプレートを用意しています．
テンプレートに従うことでカーリング思考エンジンの開発に集中できると思います．

以下では思考エンジンのテンプレートについて説明しています．

## 環境構築

テンプレートに従って思考エンジンを作成するためには，
下記のツールとライブラリをインストールする必要があります．

- C++コンパイラ(Windowsの場合Visual Studio，Linuxの場合g++等)
- [CMake](https://cmake.org/): C++のビルド用ツール
- [Boost](https://www.boost.org/): C++のライブラリ

### C++コンパイラのインストール

#### Windowsの場合

Visual Studioをインストールしてください．

#### Linuxの場合

g++をインストールしてください．
また，コンパイルが早くなるため，Ninjaのインストールをオススメします．


### CMakeのインストール


### Boostのインストール



## プロジェクトの構築

思考エンジンのソースコードを書く前に，プロジェクトを作る必要があります．
これは次の流れで行います．

1. gitリポジトリを作成します
2. Digital Curlingライブラリを取り込みます
3. ソースコードを配置します

順を追って説明します．

### 1. gitリポジトリの作成



### 2. Digital Curlingライブラリを取り込む


### 3. ソースコードの配置



```
extern/
CMakeLists.txt
main.cpp
```

ここまででビルドできるはずです．`CMakeLists.txt`が配置されているディレクトリで次のコマンドを実行してください．

```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
cmake --build . --config Debug
```

## 思考エンジンの作成

main.cpp内のTODOコメントがある箇所を編集していきます．

### リリースビルド

リリースビルドを行うことでコンパイラによって最適化が行われ，より高速なバイナリが作成されます．
リリースビルドには次のコマンドを実行します．

```
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --config Release
```