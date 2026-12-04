# CI: simulated ARM platforms (QEMU) and optional real hardware

The validation jobs (`test-sim-arm64-core24`, `test-sim-arm64-core26`) in
`.github/workflows/snap-ci.yml` run the OpenCL CTS smoke suite on **simulated
ARM platforms**: QEMU-emulated aarch64 Ubuntu guests that are provisioned on
the runner by the [image-garden](https://snapcraft.io/image-garden) snap and
driven by [`spread`](https://github.com/canonical/spread) through its `adhoc`
backend. Because they need no credentials and no physical devices, they run on
every PR and push.

Optionally, the same suite can also run on **real ARM hardware** (a Raspberry
Pi 5) via [Testflinger](https://canonical-testflinger.readthedocs-hosted.com/)
and [spread-plus](https://github.com/canonical/spread-plus), the spread fork
that ships a native Testflinger backend. See the *Real hardware (optional)*
section below.

## How it works

```
build job ──► arm64 snap artifact
                    │
validation job ─► download artifact, rename to opencl-cts.snap
                    │
            image-garden.spread garden:<system>:tests/
                    │  1. image-garden downloads an Ubuntu cloud image for
                    │     aarch64 and provisions the guest (cloud-init)
                    │  2. boots it under QEMU (KVM-accelerated on the native
                    │     ARM runner, TCG emulation elsewhere)
                    │  3. spread SSHes in and copies the project files
                    │     (incl. the snap)
                    │  4. runs tests/board/opencl-cts/task.yaml
                    └──  installs the host Mesa ICD (Rusticl on llvmpipe —
                         pure software OpenCL, no GPU in the VM), sideloads
                         the snap with `snap install --dangerous` and runs a
                         smoke subset of the CTS tests.
                    │
publish-arm64-* ─► publish the arm64 snap to the Snap Store, but only if the
                    validation of the matching base passed
```

The guest provisioning is performed by the image-garden snap; the spread
`garden` backend (type `adhoc`) in `spread.yaml` wires it up through the
scripts in `spread/scripts/`, which are adapted from
[canonical/docker-snap](https://github.com/canonical/docker-snap) (MIT):

- `allocate.sh` — provisions and boots the guest, waits for SSH, prints the
  address spread connects to. Bounds a stuck allocation with a watchdog so the
  job fails with a clear message instead of hanging.
- `discard.sh` — shuts the guest down after the task finishes.
- `prepare-firmware.sh` — fixes up the aarch64 EFI vars image size that
  image-garden's snap packaging gets wrong.
- `wait-for-ssh.sh` — polls for the guest's SSH banner (used when running
  emulated, where the port forward exists before sshd is up).
- `watchdog.sh` — hand-rolled `timeout(1)` replacement (the host binary is not
  reachable from inside the snap-confined spread).

### Simulated systems

| System | Guest | Snap base |
|--------|-------|-----------|
| `ubuntu-cloud-24.04.arm64` | Ubuntu 24.04 cloud image, aarch64 | core24 |
| `ubuntu-cloud-26.04.arm64` | Ubuntu 26.04 cloud image, aarch64 | core26 |

The jobs run on the `ubuntu-24.04-arm` GitHub runner, so the aarch64 guest is
KVM-accelerated (near-native speed). Without `/dev/kvm` (e.g. when running on
an amd64 host) image-garden falls back to TCG emulation — much slower but
functional; cold provisioning then takes up to ~45 minutes, which is what the
`kill-timeout` in the `garden` backend bounds.

Since there is no GPU inside the VM, Mesa's Rusticl OpenCL implementation runs
on **llvmpipe** (pure software). That is the same userspace driver stack as on
the Raspberry Pi, just on a software backend — good enough to validate that
the snap installs and the CTS binaries run on arm64. The smoke subset is kept
small per system (`SMOKE_PREFIXES: api basic buffer`) to bound the runtime.

### Publish gating

The arm64 snaps are only published to the Snap Store once their validation on
the simulated ARM platform succeeded:

- `publish-arm64-core24` runs after `test-sim-arm64-core24` and releases the
  core24 arm64 snap to `edge`.
- `publish-arm64-core26` runs after `test-sim-arm64-core26` and releases the
  core26 arm64 snap to `core26/edge`.

Each base is gated on its own validation job, so a failure on one base only
holds back that base's arm64 release. The amd64 snaps are not gated and are
published straight from the `build` job. Like the build job, publishing only
happens on pushes to the default branch (never on PRs).

The validation jobs share their steps through the local composite action in
`.github/actions/spread-arm-test/`, which also knows how to drive the
`testflinger` backend for real-hardware runs.

## Real hardware (optional)

The `testflinger` backend in `spread.yaml` targets a **Raspberry Pi 5** queue
(`rpi5b`) at `testflinger.canonical.com`. It is not used by the default CI
jobs; run it locally or re-enable a CI job with `backend: testflinger` if you
have the credentials.

The `rpi5-*` systems use a pre-installed Ubuntu SD image (`image:` shorthand)
and boot straight into a reachable system. On the Pi the CTS runs against Mesa
Rusticl on the V3D GPU driver.

### Why spread-plus and not upstream spread

Upstream `spread` has no Testflinger backend. Use
[spread-plus](https://github.com/canonical/spread-plus), which is fully
compatible with the `spread.yaml` format and adds the `testflinger` backend.
The composite action installs a **pinned release** (currently `2026.09.22`) so
runs are reproducible. You can also install it locally:

```
go install github.com/canonical/spread-plus/cmd/spread@latest
```

### SSH authentication (reserve-key)

The spread entry for each hardware system in `spread.yaml` looks like:

```yaml
- rpi5-core24:
    queue: rpi5b
    image: https://cdimage.ubuntu.com/.../ubuntu-24.04.4-preinstalled-server-arm64+raspi.img.xz
    username: ubuntu
    reserve-key: gh:replace-with-your-github-user
    ssh-rsa-key: '$(HOST: echo "$SPREAD_SSH_KEY")'
```

- `reserve-key: gh:<your-github-username>` tells Testflinger to import the
  public SSH keys of that GitHub account into the device. spread-plus does
  **not** expand environment references in this field, so CI substitutes the
  value (from the `SPREAD_RESERVE_KEY` variable) into `spread.yaml` with `sed`
  before running.
- `ssh-rsa-key` is the **private** key whose public half is on that GitHub
  account (see `https://github.com/<your-github-username>.keys`). spread
  expands `$(HOST: echo "$SPREAD_SSH_KEY")` on the runner, so the key is read
  from the `SPREAD_SSH_KEY` secret.

## GitHub secrets and variables

| Name | Type | Required for | Description |
|------|------|--------------|-------------|
| `SNAPCRAFT_STORE_CREDENTIALS` | secret | `build` and `publish-arm64-*` jobs | Snap Store credentials used to publish the built snaps to the store on pushes to the default branch (amd64 from the `build` job, arm64 from the gated `publish-arm64-*` jobs). Not used by the validation jobs. |
| `TESTFLINGER_CLIENT_ID` | secret | optional hardware runs | OAuth2 client ID that can submit jobs to the `rpi5b` queue. |
| `TESTFLINGER_SECRET_KEY` | secret | optional hardware runs | OAuth2 client secret paired with `TESTFLINGER_CLIENT_ID`. |
| `SPREAD_SSH_KEY` | secret | optional hardware runs | Private SSH key used by spread to connect to the board. Its public half must be on the GitHub account named by `SPREAD_RESERVE_KEY`. Store it **as a single-line value** (e.g. the base64/one-line form of the PEM). |
| `SPREAD_RESERVE_KEY` | variable | optional hardware runs | The reserve key account, e.g. `gh:your-github-username`. Public identifier (only used to look up the account's public keys), so it is stored as a variable and injected into `spread.yaml` at run time. |

The simulated-platform validation jobs require **no secrets at all**.

## Running the tests

- **In CI:** the `test-sim-arm64-*` jobs run on every PR and push for both
  snap bases (`core24`, `core26`). On push to the default branch, the arm64
  snaps are published to the Snap Store only after their validation passed
  (see *Publish gating* above).
- **Locally (simulated):** install the image-garden snap, place an
  `opencl-cts.snap` at the repo root, and run:

```
sudo snap install image-garden
sudo snap install image-garden+qemu-aarch64   # aarch64 guest emulator
sudo chmod 666 /dev/kvm 2>/dev/null || true   # optional: KVM acceleration
image-garden.spread garden:tests/             # or: garden:ubuntu-cloud-24.04.arm64:tests/
```

On an amd64 host the aarch64 guest runs under TCG emulation — expect slow
boots and test runs. On an aarch64 host with `/dev/kvm` it is near-native.

- **Locally (real hardware, optional):** install spread-plus, export the
  Testflinger credentials from the table above, and run:

```
export TESTFLINGER_CLIENT_ID=... TESTFLINGER_SECRET_KEY=...
export SPREAD_SSH_KEY="$(cat ~/.ssh/id_ed25519)"
sed -i "s|gh:replace-with-your-github-user|gh:your-github-username|" spread.yaml
spread testflinger:tests/   # or: spread testflinger:rpi5-core24:tests/
```

Use `spread -list` (or `image-garden.spread -list`) to print the job matrix
without running it.

## Troubleshooting

- **Slow first run** — the first cold run downloads the cloud image and
  provisions the guest. Without KVM this can take tens of minutes; the
  `kill-timeout: 45m` in the `garden` backend bounds a stuck allocation.
- **Guest boot hangs** — the allocate watchdog fails the job with a clear
  message instead of hanging. Serial console logs end up in `.image-garden/`
  and can be inspected locally.
- **`image-garden could not allocate ...`** — check the image-garden output
  above the message; common causes are a missing `image-garden+qemu-aarch64`
  component snap or a wrong-sized EFI vars image (see `prepare-firmware.sh`).
- **`clGetPlatformIDs failed` at test start** — the OS image on the device is
  older than your GPU support; try the newer base (see README).
