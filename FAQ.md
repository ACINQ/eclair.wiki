## What does it mean for a channel to be "enabled" or "disabled" ?

A channel is disabled if a `channel_update` message has been broadcast for that channel with the `disable` bit set (see [BOLT 7](https://github.com/lightningnetwork/lightning-rfc/blob/master/07-routing-gossip.md#the-channel_update-message)). It means that it the channel still exists but cannot be used to route payments, until it has been re-enabled.

Suppose you're A, with the following setup:
```
A ---ab--> B --bc--> C
```
And node C goes down. B will publish a channel update for channel `bc` with the `disable` bit set.
There are other cases when a channel becomes disabled, for example when its balance goes below reserve...

Note that you can have multiple channels between the same nodes, and that some of them can be enabled while others are disabled (i.e. enable/disable is channel-specific, not node-specific).

## Where has the Windows executable gone?

Starting with version 0.3, the `.exe` Windows installer has been removed.
Follow the instructions [here](https://github.com/ACINQ/eclair/wiki/Executable-Eclair-on-Windows) if you need one.