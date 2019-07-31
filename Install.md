### Supported platforms

Eclair is supported on the following platforms:

* Linux - as an executable JAR file
* Mac OS - as an executable JAR file
* Windows - as an executable JAR file

### Prerequisites

* Java [OpenJDK 11](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot).
* [Bitcoin Core](https://github.com/bitcoin/bitcoin) 0.17.1 or newer: _synchronized_, _segwit-ready_, **_zeromq-enabled_**, _non-pruning_, _tx-indexing_ [Bitcoin Core](https://github.com/bitcoin/bitcoin) node. 

Eclair will use any BTC it finds in the Bitcoin Core wallet to fund any channels you choose to open.
Eclair will return BTC from closed channels to this wallet.
You can configure your Bitcoin Node to use either `p2sh-segwit` addresses or `bech32` addresses, Eclair is compatible with both modes.

See below for the minimal required bitcoin configuration.

```
testnet=1
server=1
txindex=1

addresstype=p2sh-segwit

rpcuser=XXX
rpcpassword=XXX

zmqpubrawblock=tcp://127.0.0.1:29000
zmqpubrawtx=tcp://127.0.0.1:29000
```

## Manual installation (Linux, MacOS, Windows)

Download the latest JAR files from https://github.com/ACINQ/eclair/releases and move the JAR to your preferred folder.

The eclair node JAR file are named as follows, pick the one you prefer:

```shell
# Without a user interface
eclair-node-<version>.jar

# With a User Interface
eclair-node-gui-<version>.jar
```
