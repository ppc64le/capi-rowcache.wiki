# Overview

This wiki provides detailed explanations about CAPI-RowCache.

# Specifying the CAPI-RowCache property

CAPI-RowCache supports multiple CAPI-Flash cards, so that you can distribute requests across the multiple cards and can get better aggregated throughput. Each CAPI-Flash card exposes multiple (usually, two) device files, e.g. `/dev/sg0` and `/dev/sg1`. Depending on the model, each of the device files corresponds to a different flash address space, or all of the device files point to the same flash address space. You must first find out how your CAPI-Flash cards are configured and what is the size of each flash address space (a.k.a. LUN). It is beyond the scope of this wiki, and please consult the manual or the system integrator.

No matter how many CAPI-Flash cards you have and no matter how you want to use the multiple device files, CAPI-RowCache allows flexible configurations on how to use them. Here is the format of the `com.ibm.capiflash.cassandra.cache.devices` property:

```
-Dcom.ibm.capiflash.cassandra.cache.devices=<DEVICE>:<OFFSET>:<SIZE>[:<DEVICE>:...][,<DEVICE>:<OFFSET>:<SIZE>[:<DEVICE>:...],...]
```