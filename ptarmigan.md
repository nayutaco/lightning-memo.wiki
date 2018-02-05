# site

- https://github.com/nayutaco/ptarmigan

# 更新履歴

# 設定

## 設定ファイル

### ptarmiganで使用する設定ファイル
  - `ucoind`を起動したカレントディレクトリ
    - `dbucoin/` : DBディレクトリ(lmdbを使用)
  - 指定可能
    - `node.conf` : `ucoind`の基本情報
      - 初回は`dbucoin`の設定に保持し、それ以降はDBとの整合チェックに使っている
      - node_idの秘密鍵をそのまま載せているので、本来は望ましくない
      - `ucoind <node.conf> id`とすると、node_idが取得できる
    - `peer.conf` : `ucoincli`に与える、接続先ノード情報
      - ノードは、`node_id`, `ipaddr`, `port`のセットなので、それをファイルにしている
    - `fund.conf` : `ucoincli`に与える、funding情報
      - channelに入金するoutpointと、入金amountおよび相手に与えるamountを載せている
      - `c-lightning`のようにアドレスも`ptarmigan`で管理するようにするか？
      - 相手に与えるamountは、無くしてしまってよいと思っている

### ~/.bitcoin/bitcoin.conf

- 私が使っている設定
  - rpcuser/rpcpasswordはこの値でなくてもよいが、設定は必要

```text
testnet=1
server=1
txindex=1
rpcuser=bitcoinuser
rpcpassword=bitcoinpassword
```

# 起動

- 編集中