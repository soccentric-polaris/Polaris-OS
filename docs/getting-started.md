# Getting started with Polaris-OS

## Prerequisites

`make` and Docker usable without sudo (`make setup` prepares the host). The build fetches external Yocto layers from the network.

## Build

```bash
make setup
make image polaris
make sdk polaris
make swu
```

## Run

```bash
make flash DEVICE=/dev/sdX   # writes the SD card; check the device name
```

Then boot the board from the card.

## Test

Not applicable: there is no automated test directory. `make test-wiring` builds only the WebConfig and Instrumentation recipes.

## Troubleshooting

- Instrumentation is not yet in the image (see `kas/repos/polaris-instrumentation.yaml`).
