# Runner images

The images that Zerun's Firecracker VMs boot to run a GitHub Actions job.

| Image | Architectures |
|---|---|
| `ghcr.io/zerun-sh/runner-ubuntu24.04` | AMD64, ARM64 |

`runner-ubuntu24.04` is GitHub's [actions-runner](https://github.com/actions/runner) image, made bootable. It has Docker with Buildx and Compose, build tools, Python, Git and `gh`. Jobs install other languages with the `setup-*` actions.

## How a VM runs its job

Firecracker boots the image as a disk, so `ENTRYPOINT` and `CMD` have no effect. systemd starts, in order:

1. `zerun-network.service`: adds the route to Firecracker's metadata service and writes `/etc/resolv.conf`;
2. `zerun-relay.service`: [`zerun-relay`](https://github.com/zerun-sh/zerun/tree/main/relay) on port 9717. It sends the job's cache calls to the host's cache over vsock, when the host gave the VM one, and everything else to GitHub;
3. `zerun-runner.service`: reads the just-in-time runner config from `latest/meta-data/zerun/runner_jit_config` and starts the runner with it (`zerun-runner`). Once the relay answers, it sets `ZERUN_RESULTS_URL` to the relay's address on the VM's own IP;
4. reboots when the runner exits, which ends the VM.

A host with `agent.faststart` takes the job from GitHub while the VM boots. `zerun-runner` then starts `zerun-job` instead of the runner's listener. It gets the job from the agent over vsock and runs it with `Runner.Worker`. When the agent has no job for it, the listener starts as usual. The image's label `sh.zerun.faststart` tells the agent that the image can do this, and the version of its runner.

The Zerun server has already registered the runner with GitHub, so the VM holds no registration token. The runner's output is in `vm.log` on the host.

The runner does not wait for Docker, which starts at the same time. A step that needs Docker before it is up waits for it.

## Our build of the runner

The image runs GitHub's runner built from its release tag with one patch, `ubuntu24.04/runner/results-url.patch`. Where the runner gives JavaScript and Docker actions `ACTIONS_RESULTS_URL`, the patch gives them `ZERUN_RESULTS_URL` instead when it is set. Their cache calls then reach the relay. Nothing else changes, and without `ZERUN_RESULTS_URL` the runner does what GitHub's does.

The build checks that the patch is in the built `Runner.Worker.dll`. When a new runner release no longer takes the patch, the build fails and hosts keep the image they have: fix the patch, or ship without it by deleting the `COPY --from=runner` and `rm -rf /home/runner/bin` lines.

The Runner watch workflow builds GitHub's newest runner release with the patch every day. It fails when a release no longer takes the patch, and notes when a newer runner is out.

GitHub's cache client downloads in parallel only from a host that ends in `.blob.core.windows.net`. `/etc/hosts` gives the relay such a name, `zerun-cache.blob.core.windows.net`, and the relay offers it to `zerun-cache` for the links of the VM's own steps. A host uses it only with `azure_name: true` in its `cache.yaml`. Containers do not read the VM's `/etc/hosts`, so their links keep the VM's address. Nothing goes to Azure, and no account can take the name: Azure allows no hyphens in one.

The relay comes from `downloads.zerun.sh/relay/<version>/`, checked against that release's `SHA256SUMS`. `ZERUN_RELAY_VERSION` picks one; the default, `latest`, takes the newest. The build fails if that release's relay does not have the `-blob-host` flag, does not serve images, or comes without `zerun-job`.

## Images from Docker Hub

Docker asks the relay for Docker Hub's images first, and the relay asks the host. A host that keeps them (`docker_hub` in its `cache.yaml`) serves them without a pull that counts towards Docker Hub's limit. When the relay or the host has no answer, Docker pulls from Docker Hub.

- `/etc/docker/daemon.json` sets this for `docker pull` and `docker build`.
- `/home/runner/.docker/buildx/buildkitd.default.toml` sets it for the builders of `docker buildx`, such as the one of `docker/setup-buildx-action`. A workflow that gives a builder its own configuration does not use this file.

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

Change `RUNNER_VERSION` in `ubuntu24.04/Dockerfile`. It picks both GitHub's image and the source our build patches. GitHub stops giving jobs to runners that are too old.
