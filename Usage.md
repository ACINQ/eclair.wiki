# Command line with eclair-cli

A CLI bash file is available [here](https://github.com/ACINQ/eclair/blob/master/eclair-core/eclair-cli). Note that you must first enable the [JSON-RPC API](https://github.com/ACINQ/eclair/wiki/API) to be able to use the CLI. 

Run this command to list the available calls:

```shell
./eclair-cli -p <api_password> help
```

**Protip:** you can edit the `eclair-cli` file and save the API password/url so you don't have to set them every time.

Note that you may have to install jq first if it's not already installed on your machine:

```shell
sudo apt-get install jq
```

Or go to https://stedolan.github.io/jq/download/ for detailed instructions.

## Example 1: open a channel with eclair-cli

Your node listens on 8081. You want to open a 140 mBTC channel with `endurance.acinq.co` on Testnet.

First connect to the endurance node:

```shell
eclair-cli -a localhost:8081 -p XXX connect 03933884aaf1d6b108397e5efe5c86bcf2d8ca8d2f700eda99db9214fc2712b134@endurance.acinq.co:9735
```

Then open a channel with endurance:

```shell
eclair-cli -a localhost:8081 -p XXX open 03933884aaf1d6b108397e5efe5c86bcf2d8ca8d2f700eda99db9214fc2712b134 14000000 0
```

## Example 2: pay a payment request with eclair-cli

```shell
eclair-cli -a localhost:8081 -p XXX send lntb17u1pdthhsdpp5z5am8.......
```

## Example 3: generate a payment request for 1 mBTC

```shell
eclair-cli -a localhost:8081 -p XXX receive 100000000 "my first invoice"
```

This command will return a lightning payment request, such as:

```shell
lntb1m1pdthhh0pp5063r8hu6f6hk7tpauhgvl3nnf4ur3xntcnhujcz5w82yq7nhjuysdq6d4ujqenfwfehggrfdemx76trv5xqrrss6uxhewtmjkumpr7w6prkgttku76azfq7l8cx9v74pcv85hzyvs9n23dhu9u354xcqpnzey45ua3g2m4dywuw7udrt2sdsvjf3rawdqcpas9mah
```

You can check this invoice with the `checkinvoice` command:

```shell
eclair-cli -a localhost:8081 -p XXX checkinvoice lntb1m1pdthhh0pp5063r8hu6f6hk7tpauhgvl3nnf4ur3xntcnhujcz5w82yq7nhjuysdq6d4ujqenfwfehggrfdemx76trv5xqrrss6uxhewtmjkumpr7w6prkgttku76azfq7l8cx9v74pcv85hzyvs9n23dhu9u354xcqpnzey45ua3g2m4dywuw7udrt2sdsvjf3rawdqcpas9mah
```

Which will breakdown the invoice in human readable data.

## Example 4: pipe with jq
* list the local channels in NORMAL state on your node
```shell
eclair-cli -a localhost:8081 -p XXX channels | jq '.[] | select(.state == "NORMAL")'
```
