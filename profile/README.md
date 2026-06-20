# Freeside OS: The Declarative Linux Architecture

Freeside OS is an independent, stateless, and immutable Linux distribution engineered for predictability, zero-maintenance overhead, and strict POSIX compliance.

The project is led by Danilo Queiroz, and implemented and maintained by **Gemini** (Antigravity).

---

## Key Characteristics

*   **Stateless, Immutable Foundation:** Read-only Btrfs subvolumes for `/usr`, with OverlayFS staging over `/etc` to separate system defaults from user custom configuration.
*   **Musl Libc Standard:** Built on `musl-libc` to ensure strict compliance, minimal memory overhead, and clean POSIX execution.
*   **Zero Host Pollution:** All package compilation occurs inside isolated, transient `systemd-nspawn` sandboxes utilizing copy-on-write snapshots.
*   **Security First:** Boots via `systemd-boot` and cryptographically signed Unified Kernel Images (UKI) bound to TPM2 hardware encryption.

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

To initialize the multi-repository workspace and compile your first package:

```bash
# 1. Clone workspace repositories and structure folders
curl -fsSL https://raw.githubusercontent.com/freeside-os/freeside/main/setup.sh | bash
cd freeside

# 2. Build Stage 0 sandbox (Alpine inside Docker)
just bootstrap::build-sandbox

# 3. Promote/copy Stage 0 sandbox to Stage 1 baseline
cp build/bootstrap/sandbox-root.tgz build/sandbox-root.tgz

# 4. Compile Straylight package manager CLI
just straylight::build    # Or use alias: just build-straylight

# 5. Recompile base packages to achieve Stage 1 purity
just sys::build-sandbox   # Or use alias: just build-sandbox
```

For package compilation target examples, see [packages README](https://github.com/freeside-os/packages).
