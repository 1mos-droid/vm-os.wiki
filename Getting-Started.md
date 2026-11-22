# 🚀 Getting Started

> [!WARNING]
> Writing `hyperos.img` to a drive **erases that drive**. In Persistent Mode the first boot also grows the data partition into any free space behind it. Use a spare USB stick or a scratch image.

## 🧰 You need

| | |
| --- | --- |
| 💻 Machine | x86_64 with VT-x or AMD-V enabled, 4 GB RAM |
| 🐧 Build host | Linux, Python 3, and plenty of free disk (Buildroot builds are large) |
| 🦀 Rust | stable + `rustup target add x86_64-unknown-linux-musl` |
| 🧪 Optional | QEMU + `/dev/kvm` for the one-command test |

## 1️⃣ Check the repo

No root, no downloads:

```sh
scripts/validate-configs.sh
python3 scripts/test-image-tools.py
```

## 2️⃣ Build the image

Pinned: **Buildroot 2025.02.1 · Linux 6.12.20 · runit 2.1.2**. crosvm and minijail are built from checksum-pinned sources.

```sh
curl --fail --location --retry 3 \
  "https://buildroot.org/downloads/buildroot-2025.02.1.tar.xz" -o buildroot.tar.xz
echo 'a3216907e7ce1bbd38413e20b0861641b160ecc40dd7b598febb7f12984b3206  buildroot.tar.xz' | sha256sum -c -
mkdir -p buildroot && tar -xf buildroot.tar.xz -C buildroot --strip-components=1

export HOSTCC="$PWD/scripts/host-gcc-gnu17"
export BR2_CMAKE_CANDIDATES=""
make -C buildroot O="$PWD/output" BR2_EXTERNAL="$PWD/kernel-buildroot" hyperos_x86_64_defconfig
scripts/validate-configs.sh --resolved-buildroot output/.config
make -C buildroot O="$PWD/output" -j"$(nproc)"
scripts/validate-configs.sh --resolved-kernel output/build/linux-6.12.20/.config
scripts/validate-configs.sh --image output/images/hyperos.img
```

✅ You now have `output/images/hyperos.img`.

> [!TIP]
> Don't want to build? Each push to `main` uploads a `hyperos-x86_64-hybrid-<sha>` artifact from the **Build HyperOS** workflow.

## 3️⃣ Add a guest

```sh
sudo guest-images/build-alpine-guest.sh --out-dir out
sudo scripts/import-guest-image.py out/alpine-3-21-virtio output/images/hyperos.img
```

The import checks the guest's SHA-256 manifest before copying it onto the image's data partition. Debian works the same way with `build-debian-slim-guest.sh`.

## 4️⃣ Boot and start a VM

Inside the booted HyperOS, as root or a member of `hyperos`:

```sh
hyperos-vm alpine-3-21-virtio
```

This creates an **isolated** (no network) VM and starts it.

## ⚡ Or: everything in one command

On a machine with `/dev/kvm` (a nested-virtualization cloud VM works too):

```sh
sudo scripts/test-v1-release.sh --image output/images/hyperos.img
```

It boots a scratch copy in QEMU, imports Alpine, starts the VM and checks for:
- headless idle RAM before any VM starts
- KSM switched off
- the daemon starting successfully
- a ready message from the guest

Add `--uefi --ovmf PATH` for UEFI, or `--dry-run` to see the plan without root.

## 🥾 Boot menu

| Entry | What happens |
| --- | --- |
| **Persistent Mode** | Uses the `HYPEROS_DATA` partition; VMs survive reboots |
| **Stateless RAM-Only Mode** | Never touches the disk's data partition; everything lives in RAM |

## ➡️ Next

- How the pieces fit: [[Architecture]]
- Script against the daemon: [[VM API]]
- Testing in the cloud: [`docs/CLOUD_TESTING.md`](https://github.com/1mos-droid/vm-os/blob/main/docs/CLOUD_TESTING.md)
