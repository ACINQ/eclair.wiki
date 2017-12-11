## Command line with eclair-cli

An `eclair-cli` helper file is available [here](https://github.com/ACINQ/eclair/blob/master/eclair-core/eclair-cli). The following command will list the available calls to open/close a channel, send/receive a LN payment.

```shell

./eclair-cli help

```

Note that you may have to install jq first if it's not already installed on your machine:

```shell
sudo apt-get install jq
```

Or go to https://stedolan.github.io/jq/download/ for detailed instructions.