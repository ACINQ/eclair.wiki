Eclair API listens on the `eclair.api.port` port set in the [configuration](https://github.com/ACINQ/eclair/wiki/Configure). This API exposes all the necessary methods to read the current state of the node, open/close channels and send/receive payments.

 method       |  params                                       | description
 -------------|-----------------------------------------------|-----------------------------------------------------------
  getinfo     |                                               | return basic node information (id, chain hash, current block height) 
  connect     | nodeId, host, port                            | connect to another lightning node through a secure connection
  open        | nodeId, host, port, fundingSatoshis, pushMsat | opens a channel with another lightning node
  peers       |                                               | list existing local peers
  channels    |                                               | list existing local channels
  channel     | channelId                                     | retrieve detailed information about a given channel
  allnodes    |                                               | list all known nodes
  allchannels |                                               | list all known channels
  receive     | amountMsat, description                       | generate a payment request for a given amount
  send        | amountMsat, paymentHash, nodeId               | send a payment to a lightning node
  send        | paymentRequest                                | send a payment to a lightning node using a BOLT11 payment request
  send        | paymentRequest, amountMsat                    | send a payment to a lightning node using a BOLT11 payment request and a custom amount
  close       | channelId                                     | close a channel
  close       | channelId, scriptPubKey (optional)            | close a channel and send the funds to the given scriptPubKey
  help        |                                               | display available methods

#### Example: open a channel

Your node listens on 8081. You want to open a 140 mBTC channel with `endurance.acinq.co` on Testnet with a 30 mBTC `push`

```shell

curl -X POST \
  http://127.0.0.1:8081/ \
  -H 'content-type: application/json' \
  -d '{
    "jsonrpc": "2.0",
    "method": "open",
    "params": [
      "03933884aaf1d6b108397e5efe5c86bcf2d8ca8d2f700eda99db9214fc2712b134",
      "endurance.acinq.co",
      9735,
      14000000,
      3000000000
    ]
}'

```