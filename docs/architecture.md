# Architecture

High-level structure and composition model for `nix-devshells`.

## System Overview

```mermaid
flowchart LR
  Modules["modules/ (Shared devenv fragments)"] --> Shells["shells/ (Per-domain devenv shells)"]
  Pkgs["pkgs/ (Custom dev tooling packages)"] --> Shells
  Shells --> Flake["flake.nix (devShells.<system>.<name>)"]
  Flake --> Fleet["Fleet Repos (.envrc / inputs.nix-devshells.follows)"]
```

## Layout & Key Entry Points

| Path | Role | Key Entry Points |
|---|---|---|
| `flake.nix` | Composes `shells/`, `modules/`, and `pkgs/` into `devShells` across supported systems. | `flake.nix` |
| `shells/` | Domain-specific devenv modules (`default`, `workspace`, `openwrt`, language shells, etc.). | `shells/` |
| `modules/` | Shared reusable devenv module fragments included by multiple shells. | `modules/` |
| `pkgs/` | Custom packages exposed alongside shells. | `pkgs/` |
| `scripts/` | Maintenance and verification helper scripts. | `scripts/` |

## Invariants

1. **One shell per domain:** New workflows get a dedicated module under `shells/` rather than bloating unrelated shells.
2. **Fleet-wide blast radius awareness:** Changes to shared fragments in `modules/` or `#workspace` affect every repository using `inputs.nix-devshells.follows`.
