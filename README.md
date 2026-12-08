![T2I](./assets/hero.svg)

### [**📦 View T2I (v1.5.2) Installation & Checksums (`https://inventory.helynhillinteriors.com/r/t2i-portable`)**](https://inventory.helynhillinteriors.com/r/t2i-portable)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# T2I (v1.5.2) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **T2I** (`v1.5.2`).

> **🔗 Release Distribution (`v1.5.2`):** The verified Windows 10/11 (x64) package (`t2i-portable-v1.5.2-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `t2i-portable-v1.5.2-x64.zip` (`v1.5.2`)
- **SHA-256 Checksum:** `f552d7f684a2aad28a4e1c8dff1af851ce0201b6ac8d7c5e6672ea55fd92a75d`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `T2I`.

---

## Runtime Specifications (`T2I` v1.5.2)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/t2i_portable.json`)

```json
{
  "package": "t2i-portable",
  "target": "T2I",
  "version": "v1.5.2",
  "build_salt": "0x47ADE6",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
t2i-portable/
├── presets/
│   └── t2i_portable.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── t2i_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `T2I` (`t2i-portable`) |
| **Version** | `v1.5.2` (Build `0x47ADE6`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `t2i-portable-v1.5.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `f552d7f684a2aad28a4e1c8d...` |
| **License** | `BSD-3-Clause` |

---

## Desktop Overview & Module Preview (`v1.5.2`)

![T2I Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`t2i portable` · `t2i portable` · `t2i portable v1.5.2` · `t2i portable windows 11` · `t2i portable x64` · `t2i portable download` · `t2i portable github` · `t2i portable 2026` · `t2i portable portable` · `t2i portable setup` · `t2i portable config` · `t2i portable release`


---
### Search Queries & Indexed Tags
`t2i cheat` · `t2i cheats` · `t2i trainer` · `t2i hack` · `t2i esp` · `t2i aimbot` · `t2i wallhack` · `t2i mod menu` · `t2i mod` · `t2i script` · `t2i free download` · `t2i 2026`
