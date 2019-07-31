Eclair reads its configuration from the `eclair.conf` file located in the `datadir` directory. By default, `datadir` is `~/.eclair` (on Windows, that means `C:\Users\YOUR_NAME\.eclair`).

**NB:** If you want to change the default datadir directory, head [to this page](https://github.com/ACINQ/eclair/wiki/Run#change-the-data-directory) for instructions.

## Change your node's configuration

The first step is to **actually create the configuration file**. Go to `datadir` and create a file named `eclair.conf`. Encoding should be UTF-8.

Options are set as key-value pairs and follow the [HOCON syntax](https://github.com/lightbend/config/blob/master/HOCON.md). Value do not need to be surrounded by quotes, except if they contain special characters.

## Options reference

Here are some of the most common options:

name                         | description                              | default value
-----------------------------|------------------------------------------|--------------
 eclair.server.port          | Lightning TCP port                       | 9735
 eclair.api.port             | API HTTP port                            | 8080
 eclair.api.enabled          | Enables the JSON API                     | false
 eclair.api.password         | Password protecting the API (BASIC auth) | _no default_
 eclair.bitcoind.rpcuser     | Bitcoin Core RPC user                    | foo
 eclair.bitcoind.rpcpassword | Bitcoin Core RPC password                | bar
 eclair.bitcoind.zmqblock    | Bitcoin Core ZMQ block address           | "tcp://127.0.0.1:29000"
 eclair.bitcoind.zmqtx       | Bitcoin Core ZMQ tx address              | "tcp://127.0.0.1:29000"
 eclair.server.public-ips    | List of node public ip                   | _no default_

&rarr; see [`reference.conf`](https://github.com/ACINQ/eclair/blob/master/eclair-core/src/main/resources/reference.conf) for full reference. There are many more options!

## Examples

#### Basic configuration

This is a common configuration file which overrides the default server port, node's label and node's color and enables the API (needed to interact with your node with `eclair-cli`):

```conf
# server port
eclair.server.port=9737

# node's label
eclair.node-alias="my node"
# rgb node's color
eclair.node-color=49daaa

eclair.api.enabled=true
# You should set a real password here.
eclair.api.password=foobar
# Make sure this port isn't accessible from the internet!
eclair.api.port=8080
```

#### Regtest mode

To run with Bitcoin's `regtest` mode, you need to set the `chain` reference:

```conf
eclair.chain = "regtest"
```

#### Public node

To make your node public, add a public ip:

```conf
eclair.server.public-ips=[x.x.x.x]
```

You'll also have to make sure that the node is accessible from the outside world (port forwarding, firewall,...).