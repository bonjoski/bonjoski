# Bonjo (`@bonjoski`)

[![Go Version](https://img.shields.io/badge/Go-1.27%2B-00ADD8.svg?logo=go)](https://go.dev)
[![Zero-SaaS](https://img.shields.io/badge/SaaS-Zero_(100%25_Local)-blueviolet.svg)](#architecture)
[![SLSA v1.0 / in-toto](https://img.shields.io/badge/Provenance-SLSA_v1.0_%2F_in--toto-2ea44f.svg)](https://slsa.dev)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

> **Sovereign, Local-First Security & DevEx Toolchain for AI Coding Agents.**  
> 100% local, hardware-backed workstation tools written in Go to sandbox autonomous agents, protect credentials, block hallucinated dependencies, record verifiable provenance, and persist agent memory—with zero cloud backends.

> [!NOTE]
> **Developer Tooling & Safe Harbor Scope:** Every repository listed here is an open-source, single-developer workstation utility built on standard OS primitives (Apple Seatbelt, Linux Landlock/seccomp, macOS Hypervisor/`libkrun`, Touch ID/TPM2, APFS/Linux CoW) with zero cloud telemetry and zero mandatory SaaS control planes.

---

## ⚡ 60-Second Quickstart

```bash
# 1. Install the public workstation toolchain via Homebrew
brew install bonjoski/tap/paved-road

# 2. Auto-detect your stack and wire IDE MCP servers (dry-run first, then --apply)
fabrial init --mcp
fabrial init --mcp --apply

# 3. Migrate plaintext .env keys into Touch ID / TPM2 hardware-backed storage
locksmith migrate .env

# 4. Start an amortized local session (single biometric unlock, zero wrapper hop tax)
eval "$(fabrial session begin)"

# 5. Run a worktree-local PR dry-run and verify signed BLPR-v1 receipts
fabrial check --diff --why && fabrial receipt verify
```

---

## 🏗️ Architecture

```mermaid
flowchart TD
    Agent["AI Coding Agents & Developers"]

    subgraph Control ["Control Plane"]
        Fabrial["fabrial (Multi-Tier Router & EPVP 1.0 Bus)"]
    end

    subgraph Isolation ["Execution Isolation"]
        Airlock["airlock (Tier 1: Seatbelt / Landlock / seccomp)"]
        Aegisbox["aegisbox (Tier 2: libkrun / Hypervisor microVM)"]
    end

    subgraph Identity ["Identity & Secrets"]
        Locksmith["locksmith (Biometric Vault & SPIFFE CA)"]
        Conjoiner["conjoiner (RFC 8693 / RFC 9449 DPoP Broker)"]
    end

    subgraph SupplyChain ["Supply Chain & Provenance"]
        Argus["argus (Slopsquatting Firewall & Killswitch)"]
        Soulcaster["soulcaster (Hermetic SLSA v1.0 Attestation)"]
        Bomhound["bomhound (CycloneDX Legal Attribution)"]
    end

    subgraph MemoryAndVerify ["Memory, Forensics, Checkpoints & Verification"]
        Coppermind["coppermind (Local-First AI Memory & Lenses)"]
        Tinmind["tinmind (PTY Flight Recorder & Replay)"]
        Oathgate["oathgate (CoW Time-Travel Checkpoints)"]
        Ardent["ardent (Local Model & Prompt Eval Harness)"]
        Shadesmar["shadesmar (4-Layer Trust-Boundary Explorer)"]
        Dustbringer["dustbringer (Counterfactual Security Fuzzer)"]
    end

    subgraph Distro ["Distribution & Governance"]
        Tap["homebrew-tap"]
        LockTap["homebrew-locksmith"]
        DotGH[".github (SECURITY.md & SHA-Pinned CI)"]
    end

    Agent --> Fabrial
    Fabrial -->|"Sub-15ms routine tasks"| Airlock
    Fabrial -->|"Untrusted builds & egress"| Aegisbox
    Fabrial -->|"Pre-flight vet & argus.sock"| Argus
    Fabrial -->|"Biometric leases & SVIDs"| Locksmith
    Locksmith --> Conjoiner
    Fabrial -.->|"Persistent context & audits"| Coppermind
    Airlock & Aegisbox & Argus & Locksmith & Coppermind & Soulcaster -->|"Signed BLPR-v1 DSSE receipts"| DotGH
    Ardent & Dustbringer --> Airlock & Aegisbox
    Ardent --> Tinmind
    Oathgate -.-> Tinmind & Coppermind
    Shadesmar -.-> DotGH
    Bomhound -.-> DotGH
    Tap & LockTap -.->|"brew install"| Fabrial
```

---

## 📦 Public Repository Directory (17 Repositories)

### Control Plane & Execution Isolation

- **[`fabrial`](https://github.com/bonjoski/fabrial)** — Central AI agent security fabric and dynamic multi-tier router that orchestrates all 14 public toolchain pillars with zero-hop-tax ambient routing.  
  Validates binary provenance (`pkg/pillars`), delegates `EPVP 1.0` policies (`BONJOSKI_POLICY_<TOOL>`), and wires sandboxing, secrets, and killswitches together.

- **[`airlock`](https://github.com/bonjoski/airlock)** — Tier 1 sub-15ms kernel sandbox for AI coding agents and 18+ package managers using Apple Seatbelt, Landlock LSM, and seccomp.  
  Confines fast everyday agent loops (linters, tests, builds) across up to 8 parallel worktrees with zero VM or daemon overhead.

- **[`aegisbox`](https://github.com/bonjoski/aegisbox)** — Tier 2 hardware-isolated microVM sandbox and adversarial range engine built on `libkrun`, macOS Hypervisor / Linux KVM, and ephemeral CoW workspaces.  
  Contains untrusted builds, scripts, and network-touching commands behind a hardware boundary, with a Wails Cockpit UI and Artex escape testbed.

### Identity & Secrets

- **[`locksmith`](https://github.com/bonjoski/locksmith)** — Hardware biometric secrets vault, sovereign SPIFFE X.509 CA, and MCP server backed by Touch ID, Windows Hello, and TPM2.  
  Provides amortized biometric session leases, in-memory secret slicing, and `summon-locksmith` env injection so agents never touch raw disk secrets.

- **[`conjoiner`](https://github.com/bonjoski/conjoiner)** — NIST SP 800-207A agentic IAM broker and deterministic tool gateway enforcing RFC 8693 token exchange and RFC 9449 Ed25519 DPoP proofs.  
  Enforces 30s short-lived tokens and monotonic scope attenuation so delegated subagents can never escalate beyond their parent's permissions.

### Supply Chain & Provenance

- **[`argus`](https://github.com/bonjoski/argus)** — Zero-SaaS pre-flight dependency interceptor and slopsquatting firewall powered by Cisco Project Quarry heuristics and Levenshtein auditing.  
  Blocks hallucinated or typosquatted packages before fetch and broadcasts breach signals over `argus.sock` to trigger `fabrial`'s killswitch.

- **[`soulcaster`](https://github.com/bonjoski/soulcaster)** — Runtime hermetic compiler attestation interceptor wrapping Go, Rust, C/C++, and Make toolchains with `GOPROXY=off` network isolation.  
  Hashes source trees pre- and post-compile for TOCTOU defense and emits signed in-toto v1.0 / SLSA v1.0 provenance receipts.

- **[`bomhound`](https://github.com/bonjoski/bomhound)** — High-performance CLI and Go library that enriches CycloneDX SBOMs with unabridged multi-author copyright notices and license attribution.  
  Resolves Go vanity URLs and package registries to satisfy Apache 2.0 §4c and 17 U.S.C. § 1202 legal compliance in local builds and CI.

### Memory, Forensics, Checkpoints & Verification

- **[`coppermind`](https://github.com/bonjoski/coppermind)** — Local-first MCP-native AI memory system backed by SQLite WAL (or PostgreSQL/pgvector) with hybrid BM25/vector search, knowledge graph, and scratchpads.  
  Uses hierarchical scopes and zero-API-key host-evaluated memory lenses to carry persistent invariants and run pre-commit audits across sessions.

- **[`tinmind`](https://github.com/bonjoski/tinmind)** — Zero-hop-tax PTY flight recorder and deterministic zstd/JSONL session replay engine for autonomous coding agents.  
  Scrubs secrets before disk write, renders Safe-ANSI playback, and runs compound-chain security debriefs for post-session forensics.

- **[`oathgate`](https://github.com/bonjoski/oathgate)** — Instant copy-on-write time-travel workspace checkpointing built on APFS `clonefile(2)`, Linux `FICLONE`, and a SQLite WAL DAG.  
  Lets agents snapshot and safely rewind (`os.OpenRoot`) workspace state before risky edits, integrating with `tinmind` and `coppermind` traces.

- **[`ardent`](https://github.com/bonjoski/ardent)** — Local sovereign model and prompt A/B evaluation harness that executes coding-task benchmarks inside isolated `airlock` and `aegisbox` sandboxes.  
  Tracks `pass@k` / `pass^k` SQLite WAL leaderboards with split-brain grading and `tinmind` traces to gate prompt, rule, and model upgrades.

- **[`shadesmar`](https://github.com/bonjoski/shadesmar)** — Zero-CGo local CLI and hardened `127.0.0.1:0` web explorer mapping Go services, CLIs, and MCP servers into 4-layer trust-boundary slices.  
  Surfaces architecture drift and security-boundary changes during pre-PR reviews and CI diff gating.

- **[`dustbringer`](https://github.com/bonjoski/dustbringer)** — Sandboxed, zero-CGo Go counterfactual security fuzzer and automated regression test synthesizer.  
  Executes fuzzing workloads inside `airlock` and `aegisbox` to discover boundary bypasses and emit minimal reproducible Go regression tests.

### Distribution & Governance

- **[`homebrew-tap`](https://github.com/bonjoski/homebrew-tap)** — Official public Homebrew tap distributing multi-architecture bottles and `--HEAD` formulas for the public `bonjoski` security toolchain.  
  Provides single-command installation (`brew install bonjoski/tap/<tool>`) and GoReleaser-driven upgrades for macOS and Linux.

- **[`homebrew-locksmith`](https://github.com/bonjoski/homebrew-locksmith)** — Dedicated Homebrew tap for codesigned, notarized `locksmith` binaries, its MCP server, and the `summon-locksmith` provider.  
  Separated to preserve macOS Apple Keychain and Touch ID entitlements cleanly during `brew install` and upgrades.

- **[`.github`](https://github.com/bonjoski/.github)** — Organization-wide community health files, global `SECURITY.md` disclosure policy, and SHA-pinned reusable CI/paved-road workflows.  
  Standardizes PR checks, DSSE receipt verification, and security baselines across all public `bonjoski` repositories.

---

## 🔗 Public Ecosystem Integration Matrix

| Layer | Repository | Upstream Callers / Inputs | Downstream Targets / Consumers | Integration Interface / Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | [`fabrial`](https://github.com/bonjoski/fabrial) | AI agents, developer CLI | 14 public pillars (`airlock`, `aegisbox`, `argus`, `locksmith`, etc.) | `EPVP 1.0` (`BONJOSKI_POLICY_<TOOL>`), `pkg/pillars` SHA-512 pins, DSSE receipts |
| **Execution Isolation** | [`airlock`](https://github.com/bonjoski/airlock) | `fabrial`, `ardent`, `dustbringer`, dev CLI | OS kernel (Seatbelt / Landlock / seccomp) | Sub-15ms CLI/MCP (`airlock_exec`), `BLPR-v1` DSSE receipts |
| **Execution Isolation** | [`aegisbox`](https://github.com/bonjoski/aegisbox) | `fabrial`, `ardent`, `dustbringer`, dev CLI | Hypervisor / `libkrun` microVM + CoW shadow workspace | CLI/MCP (`aegisbox_exec`), Cockpit UI, `BLPR-v1` DSSE receipts |
| **Identity & Secrets** | [`locksmith`](https://github.com/bonjoski/locksmith) | `fabrial`, `conjoiner`, `coppermind`, AI agents | macOS Secure Enclave / Touch ID / TPM2 | `~/.locksmith/locksmith.sock`, MCP STDIO, SPIFFE SVIDs, `summon-locksmith` |
| **Identity & Secrets** | [`conjoiner`](https://github.com/bonjoski/conjoiner) | AI agents, `fabrial`, `locksmith` SVIDs | Downstream MCP/CLI tools | RFC 8693 token exchange, RFC 9449 Ed25519 DPoP, monotonic scope attenuation |
| **Supply Chain** | [`argus`](https://github.com/bonjoski/argus) | `fabrial`, `aegisbox`, package managers | `fabrial` killswitch bus, local Quarry DB | Pre-flight CLI/MCP, `~/.argus/argus.sock`, signed rule packs |
| **Supply Chain** | [`soulcaster`](https://github.com/bonjoski/soulcaster) | `fabrial`, build pipelines (`go`/`cargo`/`make`) | `.fabrial/receipts/`, `.github` CI verify | Compiler wrapper, hermetic `GOPROXY=off`, in-toto/SLSA v1.0 JSONL |
| **Supply Chain** | [`bomhound`](https://github.com/bonjoski/bomhound) | Local builds, `.github` CI workflows | Release CycloneDX SBOMs | CLI & Go library (`cyclonedx-go` legal attribution enrichment) |
| **Memory & Forensics** | [`coppermind`](https://github.com/bonjoski/coppermind) | AI agents, `fabrial`, `oathgate`, `locksmith` | Local SQLite WAL / pgvector vault | MCP STDIO (`coppermind_*`), `.coppermind.yaml` scopes, 4-lens pre-commit audit |
| **Memory & Forensics** | [`tinmind`](https://github.com/bonjoski/tinmind) | AI agent PTY sessions, `ardent` eval runs | `oathgate`, post-session debriefs | Zero-hop-tax PTY wrapper, zstd/JSONL replay, `tinmind debrief --json` |
| **Memory & Forensics** | [`oathgate`](https://github.com/bonjoski/oathgate) | AI agents, `fabrial`, dev CLI | Local APFS / Linux CoW filesystem, `tinmind`/`coppermind` | `clonefile(2)` / `FICLONE` snapshots, SQLite WAL DAG, `os.OpenRoot` |
| **Testing & Architecture** | [`ardent`](https://github.com/bonjoski/ardent) | Model/prompt eval suites | `airlock`, `aegisbox`, `tinmind` | A/B eval runner, split-brain grader, SQLite WAL `pass@k` leaderboard |
| **Testing & Architecture** | [`dustbringer`](https://github.com/bonjoski/dustbringer) | Dev CLI, `fabrial`, Go packages under test | `airlock`, `aegisbox`, target repo `_test.go` | Sandboxed counterfactual fuzzer + regression test synthesizer |
| **Testing & Architecture** | [`shadesmar`](https://github.com/bonjoski/shadesmar) | Dev CLI, pre-PR reviews, CI diff gates | Target Go services, CLIs, MCP servers | Static AST analyzer + `127.0.0.1:0` 4-layer trust-boundary explorer |
| **Governance** | [`.github`](https://github.com/bonjoski/.github) | All 17 public repositories | GitHub Actions CI & OSS community health | SHA-pinned reusable workflows, `SECURITY.md`, DSSE receipt checks |
| **Distribution** | [`homebrew-tap`](https://github.com/bonjoski/homebrew-tap) | Signed GitHub Releases (GoReleaser) | Developer macOS/Linux workstations | `brew install bonjoski/tap/<tool>` (bottles + `--HEAD` formulas) |
| **Distribution** | [`homebrew-locksmith`](https://github.com/bonjoski/homebrew-locksmith) | Signed `locksmith` releases | Developer macOS workstations | Codesigned Touch ID / Keychain entitlements formula |

---

## 📌 Disclaimer

> **Independent Personal Projects:** All repositories under `@bonjoski` are independent, non-commercial personal hobby and research projects developed solely on my own time and personal hardware for single-developer workstation ergonomics. The views, designs, and code here are strictly my own and have no affiliation with, endorsement from, or relation to any current or past employer.

---

## 📄 License

Licensed under the [Apache License 2.0](LICENSE) — Copyright 2026 Ben Skolmoski.
