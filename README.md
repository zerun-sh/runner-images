# Runner images

The images that Zerun's Firecracker VMs boot to run a GitHub Actions job.

| Image | Architectures |
|---|---|
| `ghcr.io/zerun-sh/runner-ubuntu24.04` | AMD64, ARM64 |

`runner-ubuntu24.04` is GitHub's [actions-runner](https://github.com/actions/runner) image, made bootable. It has Docker with Buildx and Compose, build tools, Python, Git and `gh`. Jobs install other languages with the `setup-*` actions.

## How a VM runs its job

Firecracker boots the image as a disk, so `ENTRYPOINT` and `CMD` have no effect. systemd starts `zerun-runner.service`, which:

1. adds the route to Firecracker's metadata service and writes `/etc/resolv.conf` (`zerun-network`);
2. reads the just-in-time runner config from `latest/meta-data/zerun/runner_jit_config` and starts the runner with it (`zerun-runner`);
3. reboots when the runner exits, which ends the VM.

The Zerun server has already registered the runner with GitHub, so the VM holds no registration token. The runner's output is in `vm.log` on the host.

The runner does not wait for Docker, which starts at the same time. A step that needs Docker before it is up waits for it.

## Build

```bash
docker build -t runner-ubuntu24.04 ubuntu24.04
```

## Release

Push a tag such as `v0.1.0`. The workflow builds both architectures and pushes the image under that tag and `latest`.

A host downloads the image only when it has none, so a new `latest` does not reach a host that already runs jobs. To update one:

```bash
sudo ctr -n zerun images pull --local --snapshotter devmapper ghcr.io/zerun-sh/runner-ubuntu24.04:latest
```

## Update the runner

Change the version of `actions-runner` in `ubuntu24.04/Dockerfile`. GitHub stops giving jobs to runners that are too old.
