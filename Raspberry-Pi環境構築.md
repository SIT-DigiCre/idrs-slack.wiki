本プロジェクトでは，Slackに投稿するためのハードウェアとしてRaspberry Pi Zero WHを利用しています．  
本記事では，Raspberry Pi Zero WHのセットアップについて，実際に行った手順をもとに，簡単な説明をします．  

# Raspberry Piソフトウェアセットアップ
## Python環境構築
Raspberry PiからI2C入出力，Slackへの投稿を行うために，ドキュメント/ライブラリが多くコードが短くメンテナンスがしやすいPythonをメインの開発言語として選択しました．  
本セクションでは，Python，pip，pipenvの環境構築について説明します．
### Pythonインストール
Raspberry Pi上で`apt install python3`でインストールできるのは記事記載現在でPython3.5になっています．  
手元の開発環境ではPython3.7を使っており，pipenvもこれに合わせて作成しているので，Raspberry Pi上のPythonバージョンもこれに合わせるため，Python3.7をコンパイル，インストールします．
```
$ sudo apt update
$ sudo apt install build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev
$ curl -O https://www.python.org/ftp/python/3.7.0/Python-3.7.0.tar.xz
$ tar xf Python-3.7.0.tar.xz
$ cd Python-3.7.0
$ ./configure
$ make
$ sudo make altinstall
```
これは現時点での環境の都合上，こういった手順やコマンドになっていますが，実際の環境構築時にはaptでインストールできるバージョンや手元の開発環境で，インストール手段/バージョンを選択してください．  
ここまででPythonのインストールが終わりました．ここからは，pipのインストールに移ります．
### pipインストール
pipはPythonパッケージを容易に管理できるようにするためのツールです．インストールに関して詳しくは[pipの公式記事](https://pip.pypa.io/en/stable/installing/)を参照してください．
```
$ curl -O https://bootstrap.pypa.io/get-pip.py
$ python3 get-pip.py
```
これで完了です．ただし，後述しますが，pipenvとの都合上，記事記載現在，最新のpip==18.1は使えなかったため，1つバージョンを落とした18.0をインストールしました．
```
$ pip install pip==18.0
```
上手くいけばこれで完了です．
### pipenvインストール
Pythonでのプロジェクトで利用するパッケージ依存の問題を簡単に解消するため，ここではpipenvを利用しています．  
pipenv自体のインストールから，仮想環境のインストールまでが以下のコマンドで完了します．事前にcdでリポジトリのディレクトリに移動しておいてください．
```
$ pip install --user pipenv
$ pipenv install
```
pipenvは，記事記載現在，pip==18.1との問題を抱えています．`no module...`等のエラーが発生した場合，pip==18.0をインストールしてください．  
もし`pipenv install`がPipfile.lockとのhashチェックで失敗する場合，Raspberry Piが独自のパッケージリポジトリを利用しているなどの問題が考えられます([参考](https://github.com/pypa/pipenv/issues/1191))．その場合は，`pipenv install --skip-lock`で問題を回避することができます．  
  
ここまでで基本的なPython環境構築は終了です．