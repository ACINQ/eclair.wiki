### Supported platforms

Eclair is supported on the following platforms:

* Linux - as an executable JAR file
* Mac OS - as an executable JAR file
* Windows - as an executable JAR file. An installer is also available.

### Prerequisites

* Java [OpenJDK 11](https://jdk.java.net/11/).
* [Bitcoin Core](https://github.com/bitcoin/bitcoin) 0.16.3 or newer: _synchronized_, _segwit-ready_, **_zeromq-enabled_**, _non-pruning_, _tx-indexing_ [Bitcoin Core](https://github.com/bitcoin/bitcoin) node. 

See below for the minimal required bitcoin configuration.

```
testnet=1
server=1
rpcuser=XXX
rpcpassword=XXX
txindex=1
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

## Autoinstaller (Windows only)

The installer is available for Windows only. It will install Eclair in your Windows user's `AppData` folder and create a shortcut on your desktop pointing to the Eclair node `.exe` file.