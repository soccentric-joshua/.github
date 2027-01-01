# Joshua

Open-source embedded Linux platform for **TI Sitara AM62A**, from [SOCCENTRIC](https://github.com/Soccentric).

Joshua-OS builds the device image from meta-joshua. On the device, Joshua-Client uses Joshua-HAL to check the hardware and reports to Joshua-Server, which Joshua-Dashboard displays. Joshua-Configuration and Joshua-Instrumentation manage the device, and Joshua-HQ manages a fleet.

Start with [Joshua-OS](https://github.com/soccentric-joshua/Joshua-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-joshua.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Joshua-OS](https://github.com/soccentric-joshua/Joshua-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-joshua](https://github.com/soccentric-joshua/meta-joshua) | Yocto layer with the image recipes and board configuration |
| [Joshua-HAL](https://github.com/soccentric-joshua/Joshua-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Joshua-Client](https://github.com/soccentric-joshua/Joshua-Client) | On-device client that runs hardware checks (C++) |
| [Joshua-Server](https://github.com/soccentric-joshua/Joshua-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Joshua-Dashboard](https://github.com/soccentric-joshua/Joshua-Dashboard) | Web console for the server |
| [Joshua-PySDK](https://github.com/soccentric-joshua/Joshua-PySDK) | Python SDK for the client |
| [Joshua-Configuration](https://github.com/soccentric-joshua/Joshua-Configuration) | WebConfig, the on-device configuration service |
| [Joshua-Instrumentation](https://github.com/soccentric-joshua/Joshua-Instrumentation) | On-device management and observability services |
| [Joshua-HQ](https://github.com/soccentric-joshua/Joshua-HQ) | Fleet management |
| [Joshua-Hardware-Reference-Design](https://github.com/soccentric-joshua/Joshua-Hardware-Reference-Design) | Reference board and enclosure |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-joshua/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-joshua/.github/blob/master/SECURITY.md), not in a public issue.
