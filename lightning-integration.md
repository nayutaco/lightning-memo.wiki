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
pytest -v test.py -k ptarmigan
pytest -v test.py -k 'test_connect[eclair_eclair]'
pytest -v test.py -k 'test_forwarded_payment and ptarmigan'
```

* ログやDBは /tmp/lightning-???? 下に保存される
* 最後に失敗したテストは `<PYTEST DIR>/.cache/v/cache/lastfailed` に名前が残っている
