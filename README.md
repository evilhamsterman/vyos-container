# vyos-container
VyOS container images for use in home or network labs.

To pull a VyOS container image, use the following command:

```bash
docker pull ghcr.io/evilhamsterman/vyos:<tag>
```
Or
```bash
podman pull ghcr.io/evilhamsterman/vyos:<tag>
```

> [!Caution]
> It is **NOT** recommended to use these images in production environments. All images are released under the same terms as the [VyOS project](https://github.com/vyos/vyos-1x)

> [!Note]
> I am not associated VyOS Networks or the VyOS project in any way. These images are built from the official VyOS releases per their [documentation](https://docs.vyos.io/en/latest/installation/virtual/docker.html) as a convenience for users who want to run VyOS in a containerized environment.

## Tags
I build the latest [Stream](https://vyos.net/get/stream/) when they are released.

* `latest` - Latest Stream release
* `stream` - Latest Stream release
* `YYYY.MM-stream` - Specific Stream release. See [VyOS Stream Releases](https://vyos.net/get/stream/)
* `1.5-stream-YYYY-Qx` - Older Stream releases

## Verifying
Images are signed with [cosign](https://github.com/sigstore/cosign) keyless signing from GitHub Actions:

```bash
cosign verify \
  --certificate-identity-regexp '^https://github\.com/evilhamsterman/vyos-container/\.github/workflows/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/evilhamsterman/vyos:<tag>
```

## Building
### Requirements

* Docker
* [Taskfile](https://taskfile.dev/)
* bsdtar
* squashfs-tools-ng

### Build

1. Download the ISO file you wish to build from the [VyOS download page](https://vyos.net/get/) into the root of the repository.

2. Then run the following command in the root of this repository `task build`
