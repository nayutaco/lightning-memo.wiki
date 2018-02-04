# site

- [lightningnetwork/lnd](https://github.com/lightningnetwork/lnd)

# 更新履歴

- 2018/02/04
  - `--no-macaroons`は`lnd`だけに書いておけばよくなった？

# update application

```bash
cd $GOPATH/src/github.com/lightningnetwork/lnd
git pull && glide install
go install . ./cmd/...
```

# 設定

## ~/.lnd/lnd.conf

- [サンプル](https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf)
- 私が使っている設定

```text:~/.lnd/lnd.conf
[Application Options]
debughtlc=true
maxpendingchannels=10
no-macaroons=true
debuglevel=trace

[Bitcoin]
bitcoin.active=1
bitcoin.testnet=1
bitcoin.node=btcd
```

- [`nobootstrap=1`](https://github.com/lightningnetwork/lnd/blob/3036fc01817eedd1821c2945e04c0e79b69a8453/sample-lnd.conf#L96-L99) すると、自動的に他のノードを検索しにいかなくなるかもしれない
  - `lncli listpeers` で何も出てこないので、そうなのだろう
  - `lnd`がどうやってpeerを見つけているのかはわかっていない。mDNSか？

## ~/.btcd/btcd.conf

- 私が使っている設定

```text:~/.btcd/btcd.conf
testnet=1
txindex=1
rpcuser=nayuta
rpcpass=nayuta
```

## ~/.btcctl/btcctl.conf

- 私が使っている設定
  - rpcuserなどはbtcd.confにあわせる

```text
rpcuser=nayuta
rpcpass=nayuta
```

## ~/.lncli/lncli.conf

- そういう設定ファイルは、ありそうで、無い

# 起動

## btcd

- 起動直後はブロックの読み込みに時間がかかっているので、`btcctl`は応答できないかもしれない。待つ。

```bash
btcd > /dev/null 2>&1 &
btcctl --testnet getblockcount
```

## lnd

- 基本
  - `lnd.conf`の内容が使われるので、よく使うものはそちらに書いた方が楽。

```bash
lnd
```

- デバッグログを指定したい (`trace, debug, info, warn, error, critical`)

```bash
lnd --debuglevel=warn
```

- IPアドレスをannouncementしたい場合
  - おそらくこれを設定しない場合は、`node_announcement`にIPアドレスを入れなくなって、相手から接続しに来なくなる
  - 本当にそうなのか確認したことはないが、たぶんそうなんじゃなかろうか、という程度
    - `ptarmigan` では、「チャネル確立済み相手の`node_announcementを持っている`」「その`node_announcement`にIPv4アドレスが載っている」の場合、`ucoind`の起動時や未接続時に自動的に接続しにいく

```bash
lnd --externalip=<IP address>
```

## lncli

### create / unlock

- 新規の場合は `create`
  - `~/.lnd/data` がデフォルトのデータディレクトリなので、新規にしたい場合はこれを削除するとよい

```bash
lncli create
```

- 新規でない場合は `unlock`

```bash
lncli unlock
```

## 状態確認

- `getinfo`
  - lndの状態が分からなくなったら、取りあえずやっておこう

```bash
lncli getinfo
```

- `listpeers`
  - 接続している相手が見える

```bash
lncli listpeers
```

- ` listchannels`
  - 

## 入金

- walletにbalanceがない場合は、`lncli`でアドレスを取得し、faucetなどから入金してもらう
  - 私は[ここ](https://testnet.manu.backend.hamburg/faucet)をよく使っている

```bash
lncli newaddress np2wkh
```

- balanceの確認

```bash
lncli walletbalance
```

## invoiceの作成

- Lightning Networkで送金してもらうために、まずinvoiceを作る
  - `--amt`の単位はsatoshi
  - 成功すると `"pay_req"`に`ln`で始まる文字列が返ってくる。

```bash
lncli addinvoice --amt 100
```

## invoiceのデコード

```bash
lncli decodepayreq <invoice>
```

デコード例

```text
$ lncli decodepayreq lntb17u1pd8dmetpp5hjewt9hzeywgzj3q6373ncsv
zc8reqckl76zfzku7tmu7w5d4wzsdpzxysy2umswfjhxum0yppk76twypgxzmnwvypfqvr3cegc6qkck
9h58yrt56yrfynexpaqhtwujc6s3v5el3g7yrgsy9anxldskmqwwetw32teql70u8tvgc47rkelvtjgz
mal7x3xcpfwhnf3
{
    "destination": "035b55e3e08538afeef6ff9804e3830293eec1c4a6a9570f1e96a478dad1c86fed",
    "payment_hash": "bcb2e596e2c91c814a20d47d19e20c160e3c8316ffb4248adcf2f7cf3a8dab85",
    "num_satoshis": "1700",
    "timestamp": "1517743915",
    "expiry": "3600",
    "description": "1 Espresso Coin Panna",
    "description_hash": "",
    "fallback_addr": "",
    "cltv_expiry": "9"
}
```

- ptarmiganでも`ucoincli -t -r <invoice> 0` とすると、デコードだけする

## invoiceを使用した送金

- ここでいうinvoiceは、BOLT11形式を指す。
  - testnetの場合、`lntb`で始まる。

```bash
lncli payinvoice <invoice>
```

# lncli --help

```
$ lncli --help
NAME:
   lncli - control plane for your Lightning Network Daemon (lnd)

USAGE:
   lncli [global options] command [command options] [arguments...]

VERSION:
   0.3

COMMANDS:
     create            used to set the wallet password at lnd startup
     unlock            unlock encrypted wallet at lnd startup
     newaddress        generates a new address.
     sendmany          send bitcoin on-chain to multiple addresses.
     sendcoins         send bitcoin on-chain to an address
     connect           connect to a remote lnd peer
     disconnect        disconnect a remote lnd peer identified by public key
     openchannel       Open a channel to an existing peer.
     closechannel      Close an existing channel.
     listpeers         List all active, currently connected peers.
     walletbalance     compute and display the wallet's current balance
     channelbalance    returns the sum of the total available channel balance across all open channels
     getinfo           returns basic information related to the active daemon
     pendingchannels   display information pertaining to pending channels
     sendpayment       send a payment over lightning
     payinvoice        pay an invoice over lightning
     addinvoice        add a new invoice.
     lookupinvoice     Lookup an existing invoice by its payment hash.
     listinvoices      List all invoices currently stored.
     listchannels      list all open channels
     listpayments      list all outgoing payments
     describegraph     describe the network graph
     getchaninfo       get the state of a channel
     getnodeinfo       Get information on a specific node.
     queryroutes       Query a route to a destination.
     getnetworkinfo    getnetworkinfo
     debuglevel        Set the debug level.
     decodepayreq      Decode a payment request.
     listchaintxns     List transactions from the wallet.
     stop              Stop and shutdown the daemon.
     signmessage       sign a message with the node's private key
     verifymessage     verify a message signed with the signature
     feereport         display the current fee policies of all active channels
     updatechanpolicy  update the channel policy for all channels, or a single channel
     help, h           Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --rpcserver value        host:port of ln daemon (default: "localhost:10009")
   --tlscertpath value      path to TLS certificate (default: "/home/nayuta/.lnd/tls.cert")
   --no-macaroons           disable macaroon authentication
   --macaroonpath value     path to macaroon file (default: "/home/nayuta/.lnd/admin.macaroon")
   --macaroontimeout value  anti-replay macaroon validity time in seconds (default: 60)
   --macaroonip value       if set, lock macaroon to specific IP address
   --help, -h               show help
   --version, -v            print the version
```