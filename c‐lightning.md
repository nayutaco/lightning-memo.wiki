# toc

  * [site](#site)
  * [update application](#update-application)
  * [設定](#設定)
    * [lightningd](#lightningd)
    * [~/.bitcoin/bitcoin.conf](#bitcoinbitcoinconf)
  * [起動](#起動)
    * [bitcoind](#bitcoind)
    * [lightningd](#lightningd-1)
      * [基本](#基本)
      * [ログレベル指定](#ログレベル指定)
      * [announcementするIPアドレス指定](#announcementするipアドレス指定)
    * [lightning-cli](#lightning-cli)
      * [状態確認](#状態確認)
      * [入金](#入金)
      * [相手ノードへの接続](#相手ノードへの接続)
      * [チャネル開設](#チャネル開設)
      * [invoice作成](#invoice作成)
      * [invoiceを使用した送金](#invoiceを使用した送金)
  * [lightning-cli help](#lightning-cli-help)

# site

- [ElementsProject/lightning](https://github.com/ElementsProject/lightning)

# update application

```bash
git pull
make
```

# 設定

## lightningd

- 特になし
- `~/.lightningd/` に自動生成される
  - やり直したいときは `~/./lightningd`自体を削除すればよい
    - node_idを維持したい場合は、`~/./lightningd/lightningd.sqlite3`ファイルだけ削除する

## ~/.bitcoin/bitcoin.conf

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

## bitcoind

- 普通に起動すればよい
- `lightningd`が`~/.bitcoin/bitcoin.conf`を見に行くので、起動しているbitcoindと不一致がないようにする
  - 動いているbitcoindがregtestで、bitcoin.confがtestnetになっている、など

## lightningd

### 基本

```bash
./lightningd/lightningd --network=testnet
```

### ログレベル指定

- `debug, info, unusual, broken`

```bash
./lightningd/lightningd --network=testnet --log-level=debug
```

### announcementするIPアドレス指定

- 指定しない場合に`node_announcement`のIPアドレスが未指定になるかどうかは未確認
  - `getinfo`に出てこないので、たぶん未指定になるだろう

```bash
./lightningd/lightningd --network=testnet --ipaddr <IP address>
```

## lightning-cli

- 出力を見やすくするために`jq`しているが、なくてもよい

### 状態確認

- `getinfo`

```bash
./cli/lightning-cli getinfo | jq
```

- `listpeers`

```bash
./cli/lightning-cli listpeers | jq
```

- `listchannels`

```bash
./cli/lightning-cli listchannels | jq
```

- `listnodes`

```bash
./cli/lightning-cli listnodes | jq
```

### 入金

- walletにbalanceがない場合は、`lightning-cli`でアドレスを取得し、どこかから入金してもらう
  - `bitcoin-cli sendtoaddress <address> <amount BTC>`かfaucetになるだろう
    - 状態がおかしくなったらDBを削除することもあるので、`bitcoin-cli getnewaddress`で作ったアドレスにfaucetで入金して、`bitcoin-cli sendtoaddress`するのがおすすめ
    - 私は[このfaucet](https://testnet.manu.backend.hamburg/faucet)をよく使っている

```bash
./cli/lightning-cli newaddr
```

- 送金したら、`listfunds`の`outputs`に現れるまでしばらく待つ
  - コマンドを何度も実行するのが面倒だったら、`watch -n 30 ./cli/lightning-cli listfunds`などとしておくとよいだろう

```
./cli/lightning-cli listfunds
```

### 相手ノードへの接続

- `<port>`は、相手が9735以外の場合に指定する

```
./cli/lightning-cli connect <node_id> <ip> [<port>]
```

- connect要求したら、相手がpeerリストに現れるのを待つ
  - 表示されるまでに時間がかかることがある(announcementが多いため？)

```
./cli/lightning-cli listpeers | jq
```

### チャネル開設

- connectが成功したら、`fundchannel`でチャネル開設開始
  - `amount`の単位はsatoshi

```
./cli/lightning-cli fundchannel <node_id> <amount>
```

- fundchannel要求したら、stateが`CHANNELD_AWAITING_LOCKIN`から`CHANNELD_NORMAL`に変化するまで待つ

```
./cli/lightning-cli listpeers | jq
```

### invoice作成

- amount_msatの単位はmsatoshi
- labelとdescriptionは目印程度なので、あまり考えなくて良い
  - descriptionは、BOLT11形式のinvoiceに文字列(purpose of payment(ASCII))として載る

```
./cli/lightning-cli invoice <amount_msat> <label> <description>
```

### invoiceを使用した送金

- ここでいうinvoiceは、BOLT11形式を指す。
  - testnetの場合、`lntb`で始まる。

```
./cli/lightning-cli pay <BOLT11 invoice>
```

# lightning-cli help

```
./cli/lightning-cli help
command=dev-blockheight
description=Show current block height
command=dev-setfees
description=Set feerate in satoshi-per-kw for {immediate}, {normal} and {slow} (each is optional, when set, separate by spaces) and show the value of those three feerates
command=listnodes
description=Show all nodes in our local network view
command=getroute
description=Show route to {id} for {msatoshi}, using {riskfactor} and optional {cltv} (default 9)
command=listchannels
description=Show all known channels
command=invoice
description=Create an invoice for {msatoshi} with {label} and {description} with optional {expiry} seconds (default 1 hour)
command=listinvoice
description=(DEPRECATED) Show invoice {label} (or all, if no {label}))
command=listinvoices
description=Show invoice {label} (or all, if no {label})
command=delinvoice
description=Delete unpaid invoice {label} with {status}
command=waitanyinvoice
description=Wait for the next invoice to be paid, after {lastpay_index} (if supplied)
command=waitinvoice
description=Wait for an incoming payment matching the invoice with {label}
command=decodepay
description=Decode {bolt11}, using {description} if necessary
command=help
description=List available commands, or give verbose help on one command.
command=stop
description=Shut down the lightningd process
command=getlog
description=Show logs, with optional log {level} (info|unusual|debug|io)
command=dev-rhash
description=Show SHA256 of {secret}
command=dev-crash
description=Crash lightningd by calling fatal()
command=getinfo
description=Show information about this node
command=listconfigs
description=List all configuration options, or with [config], just that one.
command=sendpay
description=Send along {route} in return for preimage of {rhash}
command=pay
description=Send payment specified by {bolt11} with optional {msatoshi} (if and only if {bolt11} does not have amount), {description} (required if {bolt11} uses description hash) and {riskfactor} (default 1.0)
command=listpayments
description=Show outgoing payments
command=connect
description=Connect to {id} at {host} (which can end in ':port' if not default)
command=listpeers
description=Show current peers, if {level} is set, include {log}s
command=fundchannel
description=Fund channel with {id} using {satoshi} satoshis
command=close
description=Close the channel with peer {id}
command=dev-sign-last-tx
description=Sign and show the last commitment transaction with peer {id}
command=dev-fail
description=Fail with peer {id}
command=dev-reenable-commit
description=Re-enable the commit timer on peer {id}
command=dev-ping
description=Send {peerid} a ping of length {len} asking for {pongbytes}
command=dev-memdump
description=Show memory objects currently in use
command=dev-memleak
description=Show unreferenced memory objects
command=withdraw
description=Send to {destination} address {satoshi} (or 'all') amount via Bitcoin transaction
command=newaddr
description=Get a new address to fund a channel
command=listfunds
description=Show funds available for opening channels
command=dev-rescan-outputs
description=Synchronize the state of our funds with bitcoind
```