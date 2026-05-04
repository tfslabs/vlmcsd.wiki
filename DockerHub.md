# Volume License Management Service

[![Build Docker image (all architectures)](https://github.com/tfslabs/vlmcsd/actions/workflows/docker.yml/badge.svg)](https://github.com/tfslabs/vlmcsd/actions/workflows/docker.yml)
![Docker Tracker](https://img.shields.io/docker/pulls/theflightsims/vlmcsd)

**Volume License Management Service** is a free, open-source software to provide a volume-activation for Windows and Office products.

It is the replacement (or the solution for Linux) of [Key Management Services on Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/kms-activation-planning) (in term of operation), by provide less infrastructure compared to the Windows Server deployment (even the minimal one), or act as a backup solution in case the main Windows KMS Host fails.

> For guide and help (written by the original developers), [see here](https://github.com/tfslabs/vlmcsd/tree/master/man)

## Deploy Volume License Management Service on Docker

On a system having too many applications running, using Docker is the better way to deploy, maintain, and retire Volume License Management Service. Containerized `vlmcsd` for Linux are available on [Docker Hub](https://hub.docker.com/r/theflightsims/vlmcsd).

By default, the container will expose **port 1688**.

### With `docker run`

```bash
docker run -p 1688:1688 theflightsims/vlmcsd:latest
```

### With `docker compose`

You can try download the **sample** Docker compose file to start the VLMCSD [here](https://github.com/tfslabs/vlmcsd/blob/master/.docker/docker-compose.yml), or copy the composing file below

```yaml
name: vlmcsd
services:
  main-instance:
    ports:
      - 1688:1688
    healthcheck:
      test: nc -z 127.0.0.1 1688
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 15s
    restart: always
    image: theflightsims/vlmcsd:latest
```

## Configuring Volume License Management Service in your network

Please see in the [Wiki](https://github.com/tfslabs/vlmcsd/wiki#configuring-volume-license-management-service-in-your-network)

## Volume License Management Service Limitation

Please see in the [Wiki](https://github.com/tfslabs/vlmcsd/wiki#volume-license-management-service-limitation)

## Activation Error Codes

Please see in the [Wiki](https://github.com/tfslabs/vlmcsd/wiki#volume-license-management-service-limitation)
