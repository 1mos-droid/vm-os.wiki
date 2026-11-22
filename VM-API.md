# 🔌 VM API

Everything the GUI does goes through **`vmm-daemon`**, so you can script it too.

| | |
| --- | --- |
| 📍 Socket | `/run/hyperos/vmm.sock` (Unix stream) |
| 🗣️ Protocol | JSON-RPC 2.0, **one JSON object per line**, max 64 KiB |
| 🔑 Who may connect | root, or members of the `hyperos` group |
| 🚫 Not supported | batches, notifications, positional params, unknown keys |

## ⚡ Try it

```sh
sock=/run/hyperos/vmm.sock
rpc() { printf '%s\n' "$1" | socat - UNIX-CONNECT:$sock; }

rpc '{"jsonrpc":"2.0","id":"1","method":"list_vms","params":{}}'

# One request per line: keep each JSON object on a single line
rpc '{"jsonrpc":"2.0","id":"2","method":"create_vm","params":{"name":"sandbox","base_image_id":"alpine-3-21-virtio","vcpu_count":1,"ram_mib":512,"network_mode":"nat","disposable":true}}'
```

> [!TIP]
> No HyperOS box handy? Run `vmm-daemon --dry-run --socket /tmp/vmm.sock --storage-dir /tmp/hyperos` on any Linux machine. It uses a mock hypervisor and needs no root or KVM.

## 📦 VMs

| Method | Params | Returns |
| --- | --- | --- |
| `create_vm` | `name`, `base_image_id`, `vcpu_count`, `ram_mib`, `network_mode`, **`disposable`** | VM (stopped) |
| `start_vm` | `vm_id` | VM (also resumes a paused VM) |
| `pause_vm` | `vm_id` | VM |
| `stop_vm` | `vm_id` | VM. ⚠️ **hard power-off** |
| `set_balloon_ram` | `vm_id`, `ram_mib` | VM (running only) |
| `set_network_mode` | `vm_id`, `network_mode` | VM (stopped only; applies next start) |
| `list_vms` | none | `{"vms":[…]}` |

**Limits:** `name` 1–64 chars · `vcpu_count` 1–64 (≤ host CPUs) · `ram_mib` 128–3072 · `network_mode` = `isolated` / `nat` / `host-only`.

## ⏪ Snapshots

| Method | Params | Returns |
| --- | --- | --- |
| `snapshot_vm` | `vm_id` | Snapshot (VM must be stopped) |
| `list_snapshots` | `vm_id` | `{"snapshots":[…]}` oldest first |
| `restore_snapshot` | `vm_id`, `snapshot_id` | VM. Atomic; VM must be stopped |
| `delete_snapshot` | `vm_id`, `snapshot_id` | `{}` |

Snapshots are **disk-only** (cold), not RAM checkpoints. Disposable VMs can't be snapshotted.

## 📡 Packet capture

| Method | Params | Returns |
| --- | --- | --- |
| `start_capture` | `vm_id` | Capture (VM must be running with a NIC) |
| `stop_capture` | `vm_id` | Capture (idempotent) |
| `list_captures` | `vm_id` | `{"captures":[…]}` |
| `delete_capture` | `vm_id`, `capture_id` | `{}` |

📁 Files: `/var/lib/hyperos/captures/<vm_id>/<capture_id>.pcap`, capped at **256 MiB**. Capture stops automatically when the VM stops.

## 🧾 Objects

```json
// VM
{"vm_id":"b6f51eed-…","name":"demo","base_image_id":"alpine-3-21-virtio","vcpu_count":1,
 "ram_mib":1024,"balloon_target_mib":1024,"network_mode":"isolated","state":"stopped","disposable":false}

// Snapshot
{"snapshot_id":"4f281e57-…","vm_id":"b6f51eed-…","created_at":"2026-11-20T00:00:00Z"}

// Capture   (state: running | stopped | limit_reached)
{"capture_id":"0c2f6e9a-…","vm_id":"b6f51eed-…","started_at":"2026-11-22T00:00:00Z","state":"running","bytes":24}
```

VM `state` is one of `stopped` · `running` · `paused` · `failed`.

## ❗ Error codes

| Code | Meaning |
| --- | --- |
| `-32700` | Not valid JSON |
| `-32600` | Bad envelope (batch, notification, bad id) |
| `-32601` | Unknown method |
| `-32602` | Bad, missing or unknown params |
| `-32603` | Internal error |
| `-32001` | VM, image, snapshot or capture not found |
| `-32002` | Wrong state for this action |
| `-32003` | Not enough RAM, CPU or storage |
| `-32004` | Capability unavailable (KVM, crosvm, network…) |
| `-32005` | Storage or process I/O failure |

---
📄 Normative spec: [`ARCHITECTURE.md`](https://github.com/1mos-droid/vm-os/blob/main/ARCHITECTURE.md)
