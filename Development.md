# 🛠️ Development

Everything except the full image build runs on a normal Linux machine with **no root and no KVM**.

## 📦 The pieces

| Path | Language | What |
| --- | --- | --- |
| `vmm-daemon/` | Rust | The VM daemon (has a `--dry-run` mock mode) |
| `vm-control-ui/` | Rust + Slint | VM Studio |
| `desktop-shell/` | Rust + Smithay + Slint | Wayland compositor |
| `ui-kit/` | Slint | Strata design system and Inter font, shared by both UIs |
| `kernel-buildroot/` | Buildroot, shell | Kernel, initramfs, packages, runit services |
| `guest-images/` | shell | Alpine and Debian guest builders |
| `scripts/` | shell, Python | Validator, guest import, release runner |

## ▶️ Run things

```sh
# Daemon with a mock hypervisor and network: no root, no KVM
cd vmm-daemon && cargo run -- --dry-run --socket /tmp/vmm.sock --storage-dir /tmp/hyperos

# UIs with fake VMs, in a normal desktop window
cd vm-control-ui && cargo run -- --mock
cd desktop-shell && cargo run -- --mock

# Point a UI at the dry-run daemon instead
cd vm-control-ui && cargo run -- --socket /tmp/vmm.sock
```

## ✅ Before you open a PR

```sh
# every Rust crate you touched
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets

# repo-wide
scripts/validate-configs.sh
python3 scripts/test-image-tools.py
```

## 🎚️ Build features

| Crate | Default | For the image |
| --- | --- | --- |
| `desktop-shell` | `winit` (desktop window) | `--no-default-features --features kms` |
| `vm-control-ui` | `winit` | `--no-default-features --features wayland` |

`kms` needs `libseat`. Without it, `--features kms-direct` still compile-checks the KMS backend.

## 🤖 CI

| Workflow | Runs on | Checks |
| --- | --- | --- |
| **VMM Daemon CI** | PRs and `main` | fmt, clippy, tests, musl build |
| **Build HyperOS** | PRs: `validate` · `main`: full `build` | configs, image tools; full image, crosvm flags, packaged daemon smoke test, artifact upload |

## 📜 Rules that matter

- 🧾 Change the API **in `ARCHITECTURE.md` first**, then the code.
- 🐚 Never pass request values through a shell.
- 🧱 Never add `--disable-sandbox` or software-emulation fallback.
- ⚠️ Every UI that calls `stop_vm` must warn about data loss (it's a hard power-off).

Full guide: [`CONTRIBUTING.md`](https://github.com/1mos-droid/vm-os/blob/main/CONTRIBUTING.md)
