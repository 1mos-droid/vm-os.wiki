# 📐 Architecture

## 🧱 The big picture

```mermaid
flowchart TB
    subgraph usb["💽 hyperos.img"]
        p1["1 · EFI (FAT32)<br/>GRUB · kernel · initramfs"]
        p2["2 · Root (EROFS, read-only)"]
        p3["3 · Data (Btrfs)<br/>/var/lib/hyperos"]
    end
    p1 --> init["⚡ initramfs<br/>mounts root + RAM overlay"]
    p2 --> init
    init --> runit["🔁 runit<br/>zram · ksm · storage · vmm-daemon"]
    p3 --> runit
    runit --> daemon["⚙️ vmm-daemon"]
    daemon --> vms["📦 crosvm VMs"]
```

## 💽 Disk layout

| # | Size | Contents | Notes |
| :-: | --- | --- | --- |
| 1 | 100 MiB | FAT32 ESP: GRUB (UEFI + BIOS), `bzImage`, initramfs | label `HYPEROS_EFI` |
| 2 | 512 MiB | **Read-only EROFS** root (LZ4HC, deduplicated) | never written at runtime |
| 3 | 512 MiB → grows | **Btrfs** data: guest images, VM disks, snapshots, captures | grows on first Persistent boot |

Writes to `/` land in a **128 MiB RAM overlay** and vanish at reboot, so USB flash isn't worn down.

## ⚙️ What runs on the host

| Service | Job |
| --- | --- |
| `zram` | Compressed swap: zstd, 65% of RAM |
| `ksm` | Keeps kernel same-page merging **off** (it's a side channel) |
| `storage` | Mounts the Btrfs data partition; never formats anything |
| `vmm-daemon` | Owns every VM: disks, networking, crosvm processes |
| `boot-vm` | Only if requested on the kernel command line (used by the test runner) |
| `udev` · `seatd` · `desktop-shell` | Only in builds that enable the graphical packages |

No network listener, login prompt or guest is started by default.

## 💾 Storage

```text
/var/lib/hyperos/
├── base-images/<image_id>/     disk.raw + manifest.json (sha256-checked)
├── instances/<vm_id>/
│   ├── metadata.json           the VM object
│   ├── current/disk.raw        copy-on-write clone of the base
│   ├── snapshots/<id>/         read-only Btrfs snapshots
│   └── snapshot-metadata/<id>.json
└── captures/<vm_id>/<id>.pcap  packet captures (readable by the GUI user)
```

🪄 VM disks are **reflinks**: creating a VM copies no data until the guest writes.

## 🧠 Memory

| Mechanism | Effect |
| --- | --- |
| Admission control | Running VMs' max RAM must fit in `MemTotal − 768 MiB` |
| Balloon | Shrink a running guest's usable RAM on the fly |
| ZRAM | Compressed swap (not counted as admission capacity) |
| KSM | **Off**: cross-VM page sharing leaks information |

Target: **< 350 MiB** used on an idle host. *Not measured on hardware yet.*

## 🌐 Network modes

| Mode | Guest can reach | Guest can't reach |
| --- | --- | --- |
| 🔇 `isolated` | Nothing: no NIC | Everything |
| 🌍 `nat` | The public internet | Your LAN, the host, other VMs, IPv6 |
| 🔁 `host-only` | The host | Internet, other VMs |

Details: [[Security Model]].

---
📄 Full spec: [`ARCHITECTURE.md`](https://github.com/1mos-droid/vm-os/blob/main/ARCHITECTURE.md)
