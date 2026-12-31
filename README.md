![DAQiFi for Node.js: stream analog inputs over WiFi](.github/images/readme-banner.webp)

# DAQiFi for Node.js

[![npm](https://img.shields.io/npm/v/daqifi?style=flat-square&color=0083B7)](https://www.npmjs.com/package/daqifi)
[![License: MIT](https://img.shields.io/badge/license-MIT-0083B7?style=flat-square)](LICENSE)

**[Install](#install)** · **[Example](example/connect-and-stream.ts)** · **[Node-RED](#node-red)** · **[Report a problem](https://github.com/daqifi/daqifi-node/issues)** · **[daqifi.com](https://daqifi.com/)**

A small TypeScript library that reads the analog inputs of a [DAQiFi Nyquist](https://daqifi.com/) over the network.

> **This package is not in active development.** For new work, use [DAQiFi Python](https://github.com/daqifi/daqifi-python-core),
> which also connects a Nyquist to Node-RED and Home Assistant, or [DAQiFi Core](https://github.com/daqifi/daqifi-core) for .NET.

## Install

```bash
npm install daqifi
```

## Read an input

> **Use a Nyquist that is idle**, with SD logging off and no other program streaming from it. The code sets the inputs of the
> whole board and stops its stream at the end, so it would interrupt a recording or a stream that is already running.

Replace the address with the one of your Nyquist. The port is 9760 unless you changed it.

```typescript
import { DaqifiDevice } from "daqifi/dist/lib/DaqifiDevice";

async function main() {
  const device = new DaqifiDevice("192.168.1.100");
  device.on("error", (error) => console.error(error));
  device.on("streamdata", (data) => console.log(data.analogIn));

  await device.connect();
  device.analogInChannel(0, true); // analog inputs 0 to 7
  device.startStreaming(10);       // samples per second

  setTimeout(() => {
    device.stopStreaming();
    device.close();
  }, 10_000);
}

main();
```

## Node-RED

The package has a Node-RED node that streams the inputs you choose. [Its README](lib/nodered/README.md) has the settings.

## The DAQiFi family

| Project | What it is |
| --- | --- |
| [DAQiFi App](https://github.com/daqifi/daqifi-app) | See, record and analyze live signals on Windows, macOS, Linux, Android and iOS |
| [DAQiFi Live](https://github.com/daqifi/daqifi-live) | The same signals in a web page, with nothing to install: [live.daqifi.com](https://live.daqifi.com/) |
| [DAQiFi Monitor](https://github.com/daqifi/daqifi-monitor) | Long recordings on the device, collected for you and readable from anywhere (beta) |
| [DAQiFi Core](https://github.com/daqifi/daqifi-core) | The .NET SDK, and an MCP server for AI assistants |
| [DAQiFi Python](https://github.com/daqifi/daqifi-python-core) | The Python library, with notebooks, Home Assistant and Node-RED |
| [DAQiFi for LabVIEW](https://github.com/daqifi/daqifi-labview) | A module for the Python Node, and VIs |
| [DAQiFi for MATLAB](https://github.com/daqifi/daqifi-matlab) | A MATLAB package to read, record and stream, and to open recordings (beta) |
| [Nyquist Firmware](https://github.com/daqifi/daqifi-nyquist-firmware) | The firmware that runs on every Nyquist |
| [Nyquist Hardware](https://github.com/daqifi/daqifi-nyquist-hardware) | Open schematics |

---

Made by [DAQiFi](https://daqifi.com/) · [Contact](https://daqifi.com/contact-us/) · [MIT license](LICENSE)
