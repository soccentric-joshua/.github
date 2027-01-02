# Joshua

Open-source embedded Linux platform for **TI Sitara**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-joshua.github.io/ · **Target:** TI Sitara AM62x; the default Yocto board is `joshua-am62a` (AM62A)

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Joshua-OS: getting started](https://github.com/soccentric-joshua/Joshua-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Joshua-HAL: getting started](https://github.com/soccentric-joshua/Joshua-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Joshua-Server: getting started](https://github.com/soccentric-joshua/Joshua-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Joshua-PySDK: getting started](https://github.com/soccentric-joshua/Joshua-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Joshua-Hardware-Reference-Design](https://github.com/soccentric-joshua/Joshua-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Joshua-PySDK"] -->|gRPC| Client["Joshua-Client"]
  Client["Joshua-Client"] -->|gRPC results| Server["Joshua-Server"]
  Dashboard["Joshua-Dashboard"] -->|REST| Server["Joshua-Server"]
  Client["Joshua-Client"] -->|built on| HAL["Joshua-HAL"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Joshua-OS` builds the image through `meta-joshua`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Joshua-OS](https://github.com/soccentric-joshua/Joshua-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-joshua](https://github.com/soccentric-joshua/meta-joshua) | Yocto layer with the Joshua recipes and images. It builds Client, HAL, Configuration, Instrumentation |

### On the device

| Repository | What it does |
|---|---|
| [Joshua-HAL](https://github.com/soccentric-joshua/Joshua-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Joshua-Client](https://github.com/soccentric-joshua/Joshua-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Joshua-Configuration](https://github.com/soccentric-joshua/Joshua-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Joshua-Instrumentation](https://github.com/soccentric-joshua/Joshua-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Joshua-Server](https://github.com/soccentric-joshua/Joshua-Server) | C++ backend that collects results from devices and stores them in PostgreSQL |
| [Joshua-Dashboard](https://github.com/soccentric-joshua/Joshua-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Joshua-PySDK](https://github.com/soccentric-joshua/Joshua-PySDK) | Typed Python client (`joshua-sdk`) for running hardware tests from your own machine |
| [Joshua-HQ](https://github.com/soccentric-joshua/Joshua-HQ) | Fleet management: API, agent gateway and web app |

### Hardware

| Repository | What it is |
|---|---|
| [Joshua-Hardware-Reference-Design](https://github.com/soccentric-joshua/Joshua-Hardware-Reference-Design) | AM62A7 edge-AI box camera: main board and enclosure, revision A (KiCad, FreeCAD) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-joshua.github.io](https://github.com/soccentric-joshua/soccentric-joshua.github.io) | Source of the project site |

## Current status

- Joshua-HQ and Joshua-Instrumentation use different HQ protocols and are not yet connected.

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-joshua/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-joshua/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-joshua/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-joshua/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
