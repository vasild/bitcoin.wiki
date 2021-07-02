## Ports in I2P and Bitcoin Core

The [SAM v3.1](https://geti2p.net/en/docs/api/samv3) protocol does not support
ports. From the point of view of peers that use other protocols that support
ports (e.g. newer versions of SAM), a SAM v3.1 peer is connecting to them
on port 0, from a source port 0. In other words, SAM v3.1 enforces source
and destination port numbers of 0.

To allow future extensions and to best match what is happening under
the hood in SAM v3.1, Bitcoin Core sets its listening port to 0 when listening 
for incoming I2P connections and advertises its own I2P address with port 0.
Furthermore, it will not attempt to connect to I2P addresses with a non-zero port
number because it knows that, under the hood, it can only connect to I2P services
on port 0.