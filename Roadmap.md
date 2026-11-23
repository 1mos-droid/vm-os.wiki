# 🧭 Roadmap

Source of truth: [`docs/REVIEW_FIXES.md`](https://github.com/1mos-droid/vm-os/blob/main/docs/REVIEW_FIXES.md).

## ✅ Done in v0.2.0

| | Agent |
| --- | --- |
| Docs match the code · API contract v2 | 🟠 Claude |
| NAT guests limited to the internet | 🟠 Claude |
| Non-root GUI access (`hyperos` group) | 🟠 Claude |
| Disposable VMs · snapshot restore/delete · packet capture | 🟠 Claude |
| crosvm + minijail built from pinned sources | 🟢 Codex |
| KSM off by default | 🟢 Codex |
| Guest import + one-command VM boot | 🟢 Codex |
| UI and session packaging | 🟢 Codex |
| Verified boot + A/B design | 🟢 Codex |
| KMS desktop shell + VM Studio for musl | 🔵 Antigravity |
| Non-root connection with clear errors | 🔵 Antigravity |
| UI for snapshots, disposable VMs, capture, NAT | 🔵 Antigravity |
| Data-only themes · app manifest proposal | 🔵 Antigravity |

## 🔜 Next

- [ ] 🔐 **crosvm as an unprivileged user** (one UID per VM, `kvm` group)
- [ ] 🧪 **CI boot test** in QEMU
- [ ] 🥾 **Hardware acceptance**: boot, start a VM, measure idle RAM, try the graphical session
- [ ] ✅ **Verified boot**: dm-verity root, signed UEFI path, TPM measurement
- [ ] 🔄 **A/B updates** with automatic fallback

## 🛰️ Research assurance (NASA tools)

- [ ] 📜 Write the isolation rules in **FRET** (NAT never reaches your LAN, RAM limit holds, captures stay under 256 MiB, crosvm never runs as root)
- [ ] 🧮 Generate runtime monitors with **Ogma + Copilot** and run them in the daemon; a violation stops the Space
- [ ] 🚨 Show monitor alerts in VM Studio and the shell
- [ ] 🔬 **IKOS** static analysis of minijail in CI
- [ ] 📈 Export per-Space telemetry; an Analysis Space with **Open MCT** and **Telemanom** anomaly detection

## 🧪 Science Lab Space

- [ ] A guest template with Jupyter, NumPy/SciPy/SymPy, Matplotlib, **GMAT**, **OpenMDAO**, **CEA** and **WorldWind**
- [ ] Opt-in NASA simulators (**Trick**, **42**, **OpenVSP**, **Kamodo**), downloaded at build time because they use NASA's own licence
- [ ] A "Science Lab" card in the Template Store

## 🌅 Later

- [ ] 🎨 Signed catalog of themes and app templates
- [ ] 🧩 Apps as VM templates (from the manifest proposal)
