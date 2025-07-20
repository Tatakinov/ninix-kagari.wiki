# SHIORI Installation

ビルド作業が必要となるSHIORIのビルド方法などのページです。

## Requirements

- git
- C++コンパイラ
- make

下2つはDebianやUbuntuなどapt系では`build-essential`のようなパッケージで一度にインストール出来ると思います。

## 前提

ここではninix-kagariのインストール先となるパスは標準のインストール先(/opt/ninix-kagari)を前提とします。

## YAYA

[yaya-shioriのfork](https://github.com/Tatakinov/yaya-shiori)の feature/improve_posix_supportブランチをビルドします。

```
$ git clone https://github.com/Tatakinov/yaya-shiori
$ cd yaya-shiori
$ git switch feature/improve_posix_support
$ make -f makefile.linux
$ mkdir /opt/ninix-kagari/lib/yaya
$ cp libaya5.so /opt/ninix-kagari/lib/yaya/
```

### Note

Linux以外の環境(BSD)なんかはビルドに使用するMakefileが違います。
環境に合ったMakefileでビルドを行ってください。

## KAWARI

[kawariのfork](https://github.com/Tatakinov/kawari)の developブランチをビルドします。
```
$ git clone https://github.com/Tatakinov/kawari
$ cd kawari/build/src
$ git switch develop
$ make -f gcc.mak
$ mkdir /opt/ninix-kagari/lib/kawari8
$ cp ../mach/linux/libshiori.so /opt/ninix-kagari/lib/kawari8/
```

### Note

Linux以外の環境(BSD)なんかはgcc.makのMACH_TYPEをいい感じに書き換えてください。


## Kagari

[Kagariのリポジトリ](https://github.com/Tatakinov/kagari_shiori)のmasterブランチをビルドします。
また、ビルドに[sol.hpp](https://github.com/ThePhD/sol2)が必要になります。

```
$ git clone https://github.com/Tatakinov/kagari_shiori
$ cd kagari_shiori
$ mkdir -p include/sol2
$ cd include/sol2
$ curl https://github.com/ThePhD/sol2/releases/download/v3.3.0/config.hpp
$ curl https://github.com/ThePhD/sol2/releases/download/v3.3.0/forward.hpp
$ curl https://github.com/ThePhD/sol2/releases/download/v3.3.0/sol.hpp
$ cd -
$ g++ -shared -std=c++17 -o libkagari.so -I include -O2 kagari.cpp kagari_unix.cpp -llua54
$ mkdir /opt/ninix-kagari/lib/kagari
$ cp ../mach/linux/libkagari.so /opt/ninix-kagari/lib/kagari/
```

### Note

上記の例はDebianでのビルドであり、それ以外の環境だとlua5.4のライブラリのファイル名が違う場合があります。
たとえばFedoraでは
```patch
- $ g++ -shared -std=c++17 -o libkagari.so -I include -O2 kagari.cpp kagari_unix.cpp -llua54
+ $ g++ -shared -std=c++17 -o libkagari.so -I include -O2 kagari.cpp kagari_unix.cpp -llua5.4
+ $ ln -s /usr/lib64/liblua-5.4.so /opt/ninix-kagari/lib/kagari/liblua5.4.so.0
```

のようにする必要があります。
最後のシンボリックリンクはKagariのミドルウェア内で使われているライブラリをロードするために必要になります。

## Aosora

[Aosoraのリポジトリ](https://github.com/kanadelab/aosora-shiori)をビルドします。

```
$ git clone https://github.com/kanadelab/aosora-shiori
$ cd aosora-shiori
$ make
$ cd ninix
$ mkdir /opt/ninix-kagari/lib/aosora
$ cp libaosora.so /opt/ninix-kagari/lib/aosora/
$ cp aosora-* /opt/ninix-kagari/bin/
```

### VSCode拡張

※2025/07/20現在はまだupstreamが対応していません。
`https://github.com/Tatakinov/aosora-shiori`の`feature/posix_debugger_support`ブランチの
vscode-extensionをなんやかんやしてください。

[Aosoraのリリースページ](https://github.com/kanadelab/aosora-shiori/releases)から最新版の
`vscode-extension.vsix`をVSCodeにインストールします。
詳しいやり方はGoogleで調べるなどしてください。

#### 開発用のフォルダのゴーストをデバッグする

環境変数NINIX_HOMEを指定してVSCodeを起動するか、aosora-launch.sh内のninix呼び出し部分にNINIX_HOMEを追記してください。

```
$ NINIX_HOME=/path/to/dev/ghost code
```

```patch
#!/bin/sh
- AOSORA_DEBUG_BOOTSTRAP=1 ninix --ghost "$2" --exit-if-not-found
+ NINIX_HOME=/path/to/dev/ghost AOSORA_DEBUG_BOOTSTRAP=1 ninix --ghost "$2" --exit-if-not-found
exit $?
```