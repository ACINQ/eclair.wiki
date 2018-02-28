## Command line with eclair-cli

A bash `eclair-cli` helper file is available [here](https://github.com/ACINQ/eclair/blob/master/eclair-core/eclair-cli). The following command will list the available calls to open/close a channel, send/receive a LN payment.

You must first enable the [JSON-RPC API](https://github.com/ACINQ/eclair/wiki/API). Then simply run:

```shell

./eclair-cli help

```

Note that you may have to install jq first if it's not already installed on your machine:

```shell
sudo apt-get install jq
```

Or go to https://stedolan.github.io/jq/download/ for detailed instructions.