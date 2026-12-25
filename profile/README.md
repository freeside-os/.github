# Freeside OS

Freeside OS is an independent, LFS-based Linux distribution engineered for resilience, atomic updates, and reproducible builds.

The project is led by Danilo Queiroz, and implemented and maintained with **Gemini** (Antigravity).

---

## Key Characteristics

*   **Immutable & Atomic Core:** Read-only `@rootfs_*` Btrfs generations swapped atomically with instant rollback, paired with a persistent `@var` subvolume and `/etc` OverlayFS separating vendor defaults from local overrides.
*   **Declarative Package State:** Installed software is declared in `/etc/freeside/packages.toml` and reconciled via 3-way Merkle tree diff against SHA256-verified channel trees.
*   **Musl Libc & Modern Systemd Stack:** Built on `musl-libc`, Rust `uutils` coreutils, and `systemd` (init, `systemd-boot` + UKI, Discoverable Partitions, and `systemd-firstboot`).
*   **Hermetic Sandboxed Builds:** All package compilation occurs inside isolated, transient `systemd-nspawn` sandboxes with zero host library leakage.
*   **Encrypted Root & Boot:** Uses LUKS2 root encryption with optional TPM2 unlock and per-generation `systemd-boot` UKI entries (upstream UEFI Secure Boot signing planned in FLIP-0002).

---

## Documentation Quick Links

*   **Architecture & Specifications:**
    *   [System Architecture Specification](https://github.com/freeside-os/docs/blob/main/specifications/system_architecture.md)
    *   [Package Management & Deployment Specification](https://github.com/freeside-os/docs/blob/main/specifications/package_management.md)
    *   [Bootstrapping & Sandbox Specification](https://github.com/freeside-os/docs/blob/main/specifications/bootstrapping_sandbox.md)
*   **Guides:**
    *   [Local Development Guide](https://github.com/freeside-os/docs/blob/main/guides/local_development.md)
    *   [Package Packaging Guide](https://github.com/freeside-os/docs/blob/main/guides/packaging_guide.md)
*   **Reference:**
    *   [System Profiles Registry Catalog](https://github.com/freeside-os/docs/blob/main/reference/profiles_registry.md)
    *   [Configuration Metadata Schemas](https://github.com/freeside-os/docs/blob/main/reference/file_schemas.md)

---

## Local Development Setup

To initialize the multi-repository workspace and build the host tools and sandbox:

```bash
# 1. Initialize workspace repositories using rig
uvx --from "git+https://github.com/freeside-os/freeside.git#subdirectory=rig" rig utils workspace init
cd freeside

# 2. Build host developer tools (straylight, fstools, freeside-install)
rig build tools

# 3. Build or refresh the isolated musl sandbox
rig build sandbox
```

For full bootstrap instructions and package compilation examples, see the [Local Development Guide](https://github.com/freeside-os/docs/blob/main/guides/local_development.md) and [packages README](https://github.com/freeside-os/packages).
