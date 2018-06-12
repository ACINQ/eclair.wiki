Eclair reads its configuration from the `eclair.conf` file located in the `datadir` directory. By default, `datadir` is `~/.eclair`. You can override this through a parameter when launching eclair, detailed informations are available [here](https://github.com/ACINQ/eclair/wiki/Run#change-the-data-directory).

## Change your node's configuration

The first step is to **actually create the configuration file**. Go to `datadir` and create a file named `eclair.conf`. Encoding should be UTF-8.

Options are set as key-value pairs and follow the [HOCON syntax](https://github.com/lightbend/config/blob/master/HOCON.md). Value do not need to be surrounded by quotes, except if they contain special characters.

## Options reference

Here are some of the most common options:

name                         | description                              | default value
-----------------------------|------------------------------------------|--------------
 eclair.server.port          | Lightning TCP port                       | 9735
 eclair.api.port             | API HTTP port                            | 8080
 eclair.api.enabled          | Enables the JSON RPC API                 | false
 eclair.api.password         | Password protecting the API (BASIC auth) | false
 eclair.bitcoind.rpcuser     | Bitcoin Core RPC user                    | foo
 eclair.bitcoind.rpcpassword | Bitcoin Core RPC password                | bar
 eclair.bitcoind.zmq         | Bitcoin Core ZMQ address                 | tcp://127.0.0.1:29000
 eclair.server.public-ips    | List of node public ip                   | _no default_

&rarr; see [`reference.conf`](https://github.com/ACINQ/eclair/blob/master/eclair-core/src/main/resources/reference.conf) for full reference. There are many more options!


**Example**

This is a common configuration file which overrides the default server port, node's label and node's color:

```shell

# server port
eclair.server.port=9737

# node's label
eclair.node-alias="my node"

# rgb node's color
eclair.node-color=49daaa

```

To make your node public and accessible from the outside world, add a public ip:

```shell

eclair.server.public-ips=[x.x.x.x]

```