Eclair can setup a JSON-RPC API on the `eclair.api.port` port set in the [configuration](https://github.com/ACINQ/eclair/wiki/Configure). You first need to enable it:

```
eclair.api.enabled=true
eclair.api.password="changeit"
```

:rotating_light: **Attention:** Eclair's API should NOT be accessible from the outside world (similarly to Bitcoin Core API).

## Payment notification

Eclair accepts websocket connection on `ws://localhost:<port>/ws`, and emits a message containing the payment hash of a payment when receiving a payment.

## API calls

This API exposes all the necessary methods to read the current state of the node, open/close channels and send/receive payments.

  method       |  params                                                    | description
 ------------- |------------------------------------------------------------|-------------
  getinfo      |                                                            | return basic node information (id, chain hash, current block height) 
  connect      | nodeId, host, port                                         | open a secure connection to a lightning node
  connect      | uri                                                        | open a secure connection to a lightning node
  open         | nodeId, fundingSatoshis, pushMsat = 0, channelFlags = 0x01 | open a channel with another lightning node, by default push = 0 and channel is announced
  peers        |                                                            | list existing local peers
  channels     |                                                            | list existing local channels
  channels     | nodeId                                                     | list existing local channels opened with a particular nodeId
  channel      | channelId                                                  | retrieve detailed information about a given channel
  allnodes     |                                                            | list all known nodes
  allchannels  |                                                            | list all known channels
  allupdates   |                                                            | list all channels updates
  allupdates   | nodeId                                                     | list all channels updates for this nodeId
  checkinvoice | paymentRequest                                             | returns content of a lightning payment request
  findroute    | paymentRequest or nodeId                                   | checks if there is a valid payment route for this payment request or node id, and returns the route
  receive      | description                                                | generate a payment request without a required amount (can be useful for donations)
  receive      | amountMsat, description                                    | generate a payment request for a given amount
  send         | amountMsat, paymentHash, nodeId                            | send a payment to a lightning node
  send         | paymentRequest                                             | send a payment to a lightning node using a BOLT11 payment request
  send         | paymentRequest, amountMsat                                 | send a payment to a lightning node using a BOLT11 payment request and a custom amount
  checkpayment | paymentHash                                                | returns true if the payment has been received, false otherwise
  checkpayment | paymentRequest                                             | returns true if the payment has been received, false otherwise
  close        | channelId                                                  | close a channel
  close        | channelId, scriptPubKey                                    | close a channel and send the funds to the given scriptPubKey
  help         |                                                            | display available methods

#### Example: open a channel

Your node listens on 8081. You want to open a 140 mBTC channel with `endurance.acinq.co` on Testnet with a 30 mBTC `push`

1/ connect to the node with the URI:

```shell
curl -X POST \
  -H 'content-type: application/json' \
  -u :api_password \
  -d '{
    "jsonrpc": "2.0",
    "method": "connect",
    "params": [
      "03933884aaf1d6b108397e5efe5c86bcf2d8ca8d2f700eda99db9214fc2712b134@endurance.acinq.co:9735"
    ]
  }' \
  http://127.0.0.1:8081
```

2/ Open a channel with this node

```shell
curl -X POST \
  -H 'content-type: application/json' \
  -u :api_password \
  -d '{
    "jsonrpc": "2.0",
    "method": "open",
    "params": [
      "03933884aaf1d6b108397e5efe5c86bcf2d8ca8d2f700eda99db9214fc2712b134",
      14000000,
      3000000000
    ]
  }' \
  http://127.0.0.1:8081
```

Feeling tired of writing all these `curls`? Good news, a CLI bash file is available. It uses this API to interact with your node. More infos [here](https://github.com/ACINQ/eclair/wiki/Usage).