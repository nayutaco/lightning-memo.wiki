# URL

* [lightning-integration](https://github.com/cdecker/lightning-integration)
* [lightning-integration@gondo](https://github.com/nayuta-gondo/lightning-integration)

# usage

* `make clients`で全部ビルド
  * だけどgoのパッケージとか入れとかないといけない。
  * GOPATHの設定とかも
  * eclairのguiのモジュールのビルドがエラーになるけど気にしない。

# execute

* 全部

```bash
pytest -v test.py -s
```

* 一部

```bash

```

* ログやDBは /tmp/lightning-???? 下に保存される
