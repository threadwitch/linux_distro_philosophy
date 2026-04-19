# Layered OS Design Spec
## A Generic Design Pattern for a Reproducible, Declarative Personal Computing System

*This document describes a design pattern, not an implementation. Tooling options are listed for reference and analysis; no choices are assumed or implied. The intent is to make the architecture legible for review and critique.*

---

## Overview

The system is composed of four distinct layers, each with a clearly bounded domain of responsibility. Layers communicate only through explicit, documented seams. No layer reaches into another's domain. The overall design goal is: **full auditability and reproducibility at every layer, with the minimum necessary complexity at each level.**

---

## Layer 1 — Base OS Image

### Domain

Construction of a minimal, reproducible, content-addressed operating system image from source. This layer owns everything below the package management boundary: the kernel, init system, core userspace utilities, and system libraries. Nothing above this line is the base image's concern.

### Design Properties

- Built entirely from source with all inputs pinned and declared
- Output is a content-addressed, attested artifact
- No runtime mutability — the image is immutable once built
- Supply chain integrity is a first-class concern: SBOMs, provenance records, and attestation are outputs of the build, not afterthoughts
- Minimal by default: only what is required for the system to boot and for higher layers to operate

### Tooling Options

- Build systems: Buildstream, Bazel, Buck2, Yocto/OpenEmbedded
- Base distributions as substrate: Wolfi, Alpine, a fully custom LFS-style build
- Attestation and supply chain: SLSA framework, in-toto, sigstore/cosign

### What This Layer Does Not Own

User-facing packages, configuration, dotfiles, GUI applications, or any user state.

---

## ✦ Seam 1 — Image Contents Contract

**Nature:** The base image exposes a defined set of system interfaces to the layer above: a package format, a set of available system libraries, a libc and ABI version, an init system interface, and a minimal set of core tools. This contract must be explicit, versioned, and stable.

**Risk:** If the image's contents are not formally specified, the package layer accumulates hidden assumptions about what is available. Changes to the image silently break the package layer.

**Mitigation:** The image should publish a machine-readable manifest of its contents and interfaces. The package layer should declare its dependencies on that manifest explicitly, and the build process should verify the contract holds before producing artifacts.

---

## Layer 2 — Package Layer

### Domain

Declaration, build, and distribution of user-facing binary packages, above the base image. This layer owns the definition of what software is available on the system and how it is built. It does not own how that software is configured or where configuration files live.

### Design Properties

- Package definitions are pure functions: given the same inputs, they produce the same output, with no hidden state or side effects
- Packages are declared in a functional language or DSL; imperative build scripts are not acceptable as the primary declaration form
- Built artifacts are content-addressed and attested
- The build environment is hermetic: packages cannot reach outside their declared inputs at build time
- Binary outputs are distributed through a package manager whose install operations are themselves declared, not imperative

### Design Sub-problems

**Declaration language.** The functional declaration of a package — its inputs, build steps, and outputs — must be expressible in a form that is type-safe, auditable, and composable. The language or DSL chosen here has significant downstream consequences for correctness and legibility.

**Builder environment.** The environment in which packages are built must be isolated, reproducible, and itself attested. A builder factory that produces packages on a known, pinned base is the appropriate model.

**Package format.** The output format must be compatible with the base image's package manager and with the Image Contents Contract defined at Seam 1.

### Tooling Options

- Declaration languages: Nix expressions (without NixOS), Nickel, Dhall, a Haskell DSL, Guile Scheme
- Build systems: Nix, Shake, Bazel, Buck2
- Package formats: apk, deb, rpm, a custom content-addressed format
- Builder environments: Chainguard/Wolfi builder images, NixOS build sandbox, OCI container builders
- Package managers for install: apk, nix (as package manager only), a custom resolver

### What This Layer Does Not Own

Configuration of installed packages, placement of dotfiles, user preferences, or GUI application delivery.

---

## ✦ Seam 2 — Package Availability Interface

**Nature:** The package layer exposes to the configuration layer a declared set of available packages, their versions, and their expected install paths. The configuration layer depends on this interface to know what tools it can configure and where their binaries and config-loading paths live.

**Risk:** If package availability is assumed rather than declared, the configuration layer silently breaks when packages change or are removed. Configuration for a package that is not installed is undefined behavior.

**Mitigation:** The package layer should publish a machine-readable index of installed packages and their relevant paths. The configuration layer should declare its dependencies on specific packages explicitly, and the build process should verify that all configured packages are present before placing configuration.

---

## Layer 3 — Configuration and Dotfile Management

### Domain

Translation of a unified, structured configuration schema into tool-native configuration files, and their placement into the correct locations in the user's home directory. This layer owns the user's configuration state. It does not own what software is available, nor does it manage GUI applications.

### Design Properties

- Configuration is expressed once, in a unified structured form, not separately for each tool
- The unified schema is the source of truth; tool-native formats are compilation outputs
- Compilation from schema to tool-native format is a pure function: a renderer per tool, with no side effects
- Placement of files is explicit and declarative: a manifest states exactly what goes where
- No symlink farms, no runtime management, no magic resolution at shell startup
- The schema is typed: errors in configuration are caught at compile time, not at runtime
- An explicit escape hatch exists for tools whose configuration cannot be expressed in the unified schema; use of the escape hatch is marked and documented

### Design Sub-problems

**The unified schema.** The schema must be expressive enough to capture the configuration needs of a wide range of tools, while remaining strongly typed and auditable. The schema is itself a design artifact that will grow over time; it must be versioned.

**Renderers.** Each supported tool requires a renderer: a function from the tool's sub-schema to its native configuration format. Renderers are the explicit, documented boundary between the unified world and each tool's world. The set of supported tools is bounded by the set of implemented renderers.

**Placement.** File placement should be a pure function of the output manifest. The placement step is idempotent and produces no side effects beyond the files it places.

**The escape hatch.** Some tools have configuration that is too dynamic, too imperative, or too opaque to express in a typed schema. The escape hatch accepts raw configuration passthrough for these cases. Its use is always explicit and marked as outside the type-safe zone.

### Tooling Options

- Schema and renderer languages: Dhall, Nickel, Haskell (with a DSL), Nix expressions, CUE
- Existing dotfile managers as reference or substrate: chezmoi (template model), hjem (placement model), home-manager (as reference for scope, not design)
- Output formats: anything a renderer can produce — TOML, YAML, JSON, Lua, Vimscript, shell fragments, ini, etc.

### What This Layer Does Not Own

Package installation, GUI application configuration (except where Flatpak portal permissions are declared here as structured data), or any system-level configuration below the home directory boundary.

---

## ✦ Seam 3 — Portal and Permissions Declarations

**Nature:** GUI applications delivered via Flatpak operate in a sandbox and access host resources through a portal system. The permissions each application is granted must be declared somewhere. This seam defines the boundary between the configuration layer's domain (structured declarations of what access is permitted) and the GUI application layer's domain (the applications themselves).

**Risk:** If Flatpak permissions are managed imperatively or through a GUI tool, they become undeclared state — a form of drift that violates the reproducibility of the overall system.

**Mitigation:** Flatpak overrides and portal permissions should be expressible as structured data within the configuration layer's schema, compiled and placed as part of the normal configuration build process.

---

## Layer 4 — GUI Application Layer

### Domain

Delivery and sandboxing of graphical user interface applications. This layer owns the runtime environment of GUI applications and their isolation from the host system. It does not own their configuration beyond what is expressed through the portal/permissions interface at Seam 3.

### Design Properties

- Applications are self-contained, isolated artifacts with declared portal-based access to host resources
- The host system is not polluted with GUI application dependencies
- Applications are treated as trusted external artifacts, not as attested build outputs — this is an explicit, documented exception to the attestation requirement of lower layers
- Updates to applications are managed independently of the base image and package layer

### Tooling Options

- Sandboxed application formats: Flatpak, Snap, AppImage (with caveats on reproducibility)
- Permission management: Flatpak overrides via structured config, Flatseal as reference for what overrides exist
- Application sources: Flathub, curated remotes, self-hosted remotes

### What This Layer Does Not Own

Base system, user packages, configuration, or dotfiles.

---

## Summary: The Full Stack

```
┌─────────────────────────────────────────────────────────┐
│  Layer 4 — GUI Application Layer                        │
│  Domain: sandboxed GUI app delivery and isolation       │
│  Trusted external artifacts; explicit attestation gap   │
└────────────────────┬────────────────────────────────────┘
                     │
          ✦ Seam 3 — Portal and permissions declarations
                     │
┌────────────────────┴────────────────────────────────────┐
│  Layer 3 — Configuration and Dotfile Management         │
│  Domain: unified schema → tool-native config → home     │
│  Pure functional compilation; explicit placement        │
└────────────────────┬────────────────────────────────────┘
                     │
          ✦ Seam 2 — Package availability interface
                     │
┌────────────────────┴────────────────────────────────────┐
│  Layer 2 — Package Layer                                │
│  Domain: functional declaration and build of packages   │
│  Hermetic builds; content-addressed; attested outputs   │
└────────────────────┬────────────────────────────────────┘
                     │
          ✦ Seam 1 — Image contents contract
                     │
┌────────────────────┴────────────────────────────────────┐
│  Layer 1 — Base OS Image                                │
│  Domain: minimal, reproducible OS from source           │
│  Immutable artifact; full supply chain attestation      │
└─────────────────────────────────────────────────────────┘
```

---

## Cross-Cutting Concerns

These properties are not owned by any single layer but must hold across the full stack.

**Attestation.** Every layer that produces a build artifact should produce a corresponding attestation. The chain of attestation from source to running system should be unbroken and machine-verifiable.

**Versioning and pinning.** All external inputs at every layer — source repositories, base images, builder environments, application remotes — must be pinned to a specific, content-addressed version. Floating references are not acceptable.

**CI/CD.** The build and deployment of each layer should be automatable and reproducible in a CI/CD environment. A user receiving an update should receive the same artifact that was built and attested in CI.

**Escape hatches are documented debt.** Any place where the design pattern is violated — raw shell scripts, untyped configuration, unpinned inputs, unattested artifacts — is explicit, marked, and treated as technical debt with a known cost. Nothing is hidden.

---

*This document describes a pattern, not a finished design. Each seam is a candidate for further specification. Critique and revision are expected.*
