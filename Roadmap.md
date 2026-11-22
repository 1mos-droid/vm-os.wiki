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

## 🌅 Later

- [ ] 🎨 Signed catalog of themes and app templates
- [ ] 🧩 Apps as VM templates (from the manifest proposal)
