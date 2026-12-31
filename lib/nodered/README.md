# DAQiFi Nyquist node for Node-RED

Streams the analog inputs of a [DAQiFi Nyquist](https://daqifi.com/) on your network into a flow.

This node is not in active development. For new flows, use
[`daqifi-mqtt`](https://github.com/daqifi/daqifi-python-core/blob/main/docs/mqtt.md), which sends the inputs to Node-RED
over MQTT.

## Install

In your Node-RED user folder, usually `~/.node-red`:

```bash
npm install --omit=dev daqifi
```

Then start Node-RED again.

## Use it

Add the node to a flow and set the host name or address of the Nyquist, the sample rate, and the analog inputs to stream.

## License

[MIT](https://github.com/daqifi/daqifi-node/blob/main/LICENSE)
