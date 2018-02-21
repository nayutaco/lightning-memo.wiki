# site

* [ACINQ/eclair](https://github.com/ACINQ/eclair)

# install/update

* 定期的にリリースされているため、それを使用すると良い
  * [Release](https://github.com/ACINQ/eclair/releases)
* Windows/Mac/Linuxで使用可能
  * ここでは何も書いていない場合、Azure上のUbuntu16.04で動作させる
  * java環境はこのようにしてインストールするとよい
    * java8にしたが、java9は確認していない

```bash
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
```

```bash
mkdir path/to/somewhere
cd path/to/somewhere
wget https://raw.githubusercontent.com/ACINQ/eclair/master/eclair-core/eclair-cli
chmod u+x eclair-cli
```

# 設定

* [v0.2-alpha10](https://github.com/ACINQ/eclair/releases/tag/v0.2-alpha10)

## ~/.bitcoin/bitcoind

```text
testnet=1
server=1
txindex=1
rpcuser=bitcoinuser
rpcpassword=bitcoinpassword
zmqpubrawblock=tcp://127.0.0.1:29000
zmqpubrawtx=tcp://127.0.0.1:29000
```

## ~/.eclair/eclair.conf

* bitcoin.confが[デフォルト値](https://github.com/ACINQ/eclair/blob/master/eclair-core/src/main/resources/reference.conf)ならば、無くてもよいはず。
* GUI版ではない場合、APIを使えるようにしないと何もできない。
  * `eclair.api.password`の値は、ダウンロードした `eclair-cli`の8行目くらいにある `PASSWORD`も変更しておいた方がいろいろ楽だろう

```text
eclair.bitcoind.rpcuser=bitcoinuser
eclair.bitcoind.rpcpassword=bitcoinpassword
eclair.api.enabled=true
eclair.api.password=xxxxx
```

## nodeデフォルト値

* accept_channelで取得した例

```text
dust_limit_sat= 546
max_htlc_value_in_flight_msat= 100000000000
channel_reserve_sat= 400
min_depth= 2(funding額で変わる？)
htlc_minimum_msat= 1
to_self_delay= 144
max_accepted_htlcs= 30
```

# 起動

## eclair-node-x.x-yyyy.jar

```bash
java -jar eclair-node-0.2-alpha10-0beca13.jar
```

* 何もエラーがない場合、起動しても何も出力されないようである。

### エラー

* bitcoin.confとeclair.confの、JSON-RPC設定が不一致

```bash
fatal error: could not connect to bitcoind using json-rpc
```

* (testnet) bitcoindのP2WPKH nested in BIP16 P2SHのアドレスにbalanceが全部入っていない
  * 全部のbalanceがP2WPKH(in BIP16)に割り当てられていないといけない
  * bitcoindを立ち上げたばかりであれば、P2WPKH(in BIP16)のアドレスを作って、Faucetから送金した方が楽

```bash
fatal error: assertion failed: In testnet mode, make sure that all your UTXOs are p2sh-of-p2wpkh (check out our README for more details)
```

```bash
対応

$ bitcoin-cli getbalance
zzzzzzzzzzzzz
$ bitcoin-cli getnewaddress
xxxxxxxxxxxxx
$ bitcoin-cli addwitnessaddress xxxxxxxxxxxxx
yyyyyyyyyyyyy
$ bitcoin-cli sendtoaddress yyyyyyyyyyyyy zzzzzzzzzzzzz
(おそらくfeeがいくら足りないというエラーになる)
$ bitcoin-cli sendtoaddress yyyyyyyyyyyyy ZZZZZZZZZZZZZ(zzzzzzzzzzzzzからfeeを引いた額)
```

## eclair-cli

### 状態確認

- `getinfo`

```bash
./eclair-cli getinfo
```

- `peers`

```bash
./eclair-cli peers
```

- `channels`

```bash
./eclair-cli channels
```

- `allnodes`

* おそらく、announcementされたnode

```bash
./eclair-cli allnodes
```

- `allchannels`

* おそらく、announcementされたchannel

```bash
./eclair-cli allchannels
```

### 接続

* hostはドメイン名でもよい
* portはデフォルトでも省略できない

```bash
./eclair-cli connect <node_id> <host> <port>
```

### チャネル開設

* fund_satoshiの単位はsatoshi
* confirmation待ちになると`channel created`とログが出てくるようだ
  * 自分がopenしようとした場合は、まだconfirmationが達していなくても、`./eclair-cli peers`では`channels`にカウントされている
  * 相手がopenしようとした場合は、`./eclair-cli channels`で"WAIT_FOR_FUNDING_CONFIRMED"という状態になっているようだ

```bash
./eclair-cli open <node_id> <fund_satoshi>
```

* 相手からopenされ、feerate_per_kwがあまりにも違う場合はエラーを返してくる
  * 例： `local/remote feerates are too different: remoteFeeratePerKw=253 localFeeratePerKw=53760`
    * このときの`bitcoin-cli estimatefee 6`は、`0.00001015`だった(estimatesmartfeeも同じ)
      * 1015satoshiなので、ptarmiganはそれを4で割り、253にしている
      * どうやって53760という値が出てきたのだろう？

### 送金

```bash
./eclair-cli send <BOLT11 invoice>
```

### invoice作成

* amount_msatの単位はmsatoshi
* descriptionは文字列

```bash
./eclair-cli receive <amount_msat> <description>
```

