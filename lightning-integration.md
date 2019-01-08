## URL

* [lightning-integration](https://github.com/cdecker/lightning-integration)
* [lightning-integration@gondo](https://github.com/nayuta-gondo/lightning-integration)

## build

* libsecp256k1のビルドに失敗していたが、[こちら](https://github.com/JoinMarket-Org/joinmarket/wiki/Installing-the-libsecp256k1-binding)を参考にしてapt installを追加したら成功した。

```bash
sudo apt install bitcoind python3 python3-pip
sudo apt install build-essential automake pkg-config libtool libffi-dev libgmp-dev python-dev libsecp256k1-dev
python3 -m venv penv
source penv/bin/activate
pip install -r requirements.txt
```

## usage

* ビルド済みの実行ファイルを`bin/`にコピーしてもうまくいかないので、makeでビルドさせる方がよいだろう。
* `make clients`で全部ビルド
  * だけどgoのパッケージとか入れとかないといけない。
  * GOPATHの設定とかも
  * mavenは3.5.4以上だが、ubuntuの`apt`だと3.5.2しかインストールされなかったので手動でインストールした(2019/01/08)
  * eclairのguiのモジュールのビルドがエラーになるけど気にしない。

## execute

* 全部

```bash
pytest -v test.py -s
```

* 一部

```bash
# ptarmiganの入ったテストのみ実施
pytest -v test.py -k ptarmigan

# 接続(eclair--eclair)のみ実施
pytest -v test.py -k 'test_connect[eclair_eclair]'

# ptarmiganの転送関係テストのみ実施
pytest -v test.py -k 'test_forwarded_payment and ptarmigan'
```

## result

* ログやDBは /tmp/lightning-???? 下に保存される
* 最後に失敗したテストは `<PYTEST DIR>/.cache/v/cache/lastfailed` に名前が残っている

## trouble

* `bitcoind`が既に起動している
* 何かのスクリプトが起動している
* ディスクに空きがない

##

### `$ pytest -v test.py -k 'test_gossip[lightning_ptarmigan]'`

```
first=lightningd
second=ptarmigan

+-----+                             +-----+
|node1| (first)                     |node2| (second)
+--+--+                             +--+--+
   |                                   |
   |                                   |
+--+--+     +-----+     +-----+     +--+--+     +-----+
|node3+-----+node4+-----+node5+-----+node6+-----+node7|
+-----+     +-----+     +-----+     +-----+     +-----+

node3～7 create channels and connect node1 and node2.
```