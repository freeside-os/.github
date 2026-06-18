# Freeside OS: The Declarative Linux Architecture

Freeside OS is an independent Linux distribution built for predictability and minimal maintenance. It provides a stable environment for users who prioritize technical clarity and focus.  
The system removes unnecessary complexity found in many traditional distributions. It combines the simplicity of classic Linux environments with a declarative, systemd-native, image-based deployment architecture, resulting in a clean, efficient system optimized for performance.

## Core Philosophy & Characteristics

Freeside focuses on modern infrastructure patterns like declarative manifests, monorepos, and stateless deployments.

* **Stateless, Immutable Foundation:** The base OS is separated from user configuration. The system core resides on read-only Btrfs subvolumes (/usr), while local configuration is handled via an OverlayFS design over /etc.  
* **The musl Guardrail:** The host is built on musl-libc to ensure strict POSIX compliance, reduced memory footprint, and fast execution. Proprietary GUI applications are isolated in Flatpak containers, keeping the host system free from dynamic library conflicts.  
* **Zero Host Pollution:** Packages are built within isolated, disposable systemd-nspawn sandboxes. The build environment uses Copy-on-Write (CoW) snapshots of the live system, ensuring the host remains clean without consuming permanent disk space during compilation.  
* **Memory-Safe, Rust-Native Desktop:** The desktop environment uses COSMIC, a memory-safe, Wayland-based interface written in Rust.  
* **Modern Security:** System boots utilize systemd-boot and Unified Kernel Images (UKI), integrated with TPM2 hardware-enforced Secure Boot and sbctl cryptographic enrollment.

## Straylight: The Package Engine

Freeside uses *straylight*, a custom package manager and synchronization daemon written in Rust. Instead of traditional, imperative package management, *straylight* treats the system state like a Git tree.

* **Declarative Synchronization:** A node's state is defined by a simple TOML file (/etc/freeside/packages.toml). Atomic updates synchronize the live boot layers to match the desired state.  
* **Content-Addressable Differentials:** Utilizing casync, updates pull optimized, byte-level chunk differentials directly into an offline Btrfs snapshot, allowing for seamless reboots into a new system state.  
* **Instant State Diffing & Resets:** Operators can verify configuration changes or revert the system to default settings by clearing the OverlayFS layers.

## Developer-First Toolchain

The Freeside workspace provides a fast terminal experience using modern utilities:

* **Shell & Terminal:** GPU-accelerated kitty, fish shell, and the starship prompt.  
* **Tool Management:** *mise* replaces legacy shims, providing zero-overhead polyglot environment execution.  
* **Core Utilities:** Rust-native replacements for standard tools, including uutils-coreutils, bat, ripgrep, difftastic, and gitui.  
* **Networking & Services:** Secure mesh routing via Tailscale and WireGuard, packet filtering via nftables, and remote connections using socket-activated Dropbear.

## Organization Repositories

Freeside OS development is organized into a modular workspace:

1. **bootstrap**: The Stage 0 & Stage 1 bootstrapping engine for assembling the initial rootfs and isolated musl-libc sandbox.  
2. **straylight**: The declarative, Rust-based package manager CLI.  
3. **packages**: The central repository for declarative package recipes, housing TOML metadata manifests and compilation scripts.  
4. **docs**: The source of truth for architectural blueprints, system schemas, and developer manuals.

Freeside is a practical environment built for reliability.  
