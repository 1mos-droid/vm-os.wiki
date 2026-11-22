# 🛡️ Security Model

HyperOS assumes **guests are hostile**. Each boundary below says what protects it, and the gaps are listed openly at the end.

```mermaid
flowchart LR
    g1["🦠 Guest A"] -- "❌" --- g2["📦 Guest B"]
    g1 -- "KVM + crosvm jail/seccomp" --> host["🔒 Host"]
    g1 -- "nftables: internet only" --> net(("🌐"))
    g1 -. "❌ blocked" .-> lan(("🏠 LAN"))
    gui["🖥️ GUI user<br/>(hyperos group)"] -- "Unix socket" --> host
```

## 🧱 Boundaries

| Boundary | Protection |
| --- | --- |
| 🦠 Guest → host | Hardware virtualization (KVM, no emulation fallback); crosvm keeps its **jail + seccomp** (never `--disable-sandbox`) |
| 🦠 Guest → guest | Separate VMs, separate TAP devices, forward rules drop VM-to-VM traffic; **KSM off** |
| 🦠 Guest → your LAN | `nat` mode drops guest traffic to `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `100.64/10`, multicast, reserved ranges and all IPv6 |
| 🦠 Guest → host services | An input filter drops everything from the guest TAP except replies |
| 🖥️ GUI → daemon | Socket `root:hyperos 0660`; the kernel reports who's connecting (`SO_PEERCRED`); only root and `hyperos` members get in |
| 🧾 Requests → system | Strict JSON-RPC parsing; unknown keys rejected; **no request value ever reaches a shell**; image IDs and paths validated |
| 💽 Host integrity | Read-only EROFS root, RAM overlay, no loadable kernel modules |

## 👥 Who is trusted

| Role | Can |
| --- | --- |
| root | Everything |
| `hyperos` group | **Full control of every VM.** Only give it to the person at the keyboard. |
| Anyone else | Nothing; the socket refuses them |

## 📡 Packet captures are hostile data

A `.pcap` holds exactly what the guest sent, including anything malware sends. Open it with care (keep Wireshark and its dissectors up to date).

## 🚧 Known gaps

> [!IMPORTANT]
> These are documented, not hidden. Reports that get past them in new ways are still welcome; see [`SECURITY.md`](https://github.com/1mos-droid/vm-os/blob/main/SECURITY.md).

| Gap | Plan |
| --- | --- |
| crosvm's main process runs as **root** | A2: unprivileged per-VM users in the `kvm` group |
| No **verified boot** (dm-verity, signed boot, TPM) | B5: designed in `kernel-buildroot/VERIFIED_BOOT.md` |
| A LAN using **public** IP ranges isn't covered by the NAT block | Use `isolated` mode on such networks |
| Not yet tested on real hardware | Hardware acceptance runs |

## 📮 Reporting

Please report vulnerabilities **privately**. See [`SECURITY.md`](https://github.com/1mos-droid/vm-os/blob/main/SECURITY.md).
