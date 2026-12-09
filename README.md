# Forked Bitnami Kafka Docker Image

This repository provides a forked version of the [Bitnami Kafka Docker image](https://github.com/bitnami/containers/tree/main/bitnami/kafka).

As the official Legacy Bitnami image is no longer maintained, this fork allows independent maintenance and customization.

## Features

- Supports Kafka 4.x and above (KRaft mode only)
- Based on debian:sid-slim image
- Uses Official Apache Kafka directly (no dependency on Bitnami container)
- Verifies the SHA-512 checksum of the Kafka tarball at build time (4.3 and later)

## Versions

Each Kafka release line has its own directory (`3.9`, `4.0`, `4.1`, `4.2`, `4.3`). The latest is
`4.3` (Kafka 4.3.2).

## Build Instructions

```bash
cd 4.3
make        # downloads and verifies the Kafka tarball, then builds tmurakam/kafka:4.3.2
```

The Kafka tarball is downloaded by the Makefile and its SHA-512 checksum is verified before the
Dockerfile copies it into the image. Run `make clean` to remove the downloaded files.

To try the image with Docker Compose:

```bash
cd 4.3
docker compose up
```
