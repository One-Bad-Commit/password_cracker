<div align="center">

```
██████╗  █████╗ ███████╗███████╗██╗    ██╗ ██████╗ ██████╗ ██████╗
██╔══██╗██╔══██╗██╔════╝██╔════╝██║    ██║██╔═══██╗██╔══██╗██╔══██╗
██████╔╝███████║███████╗███████╗██║ █╗ ██║██║   ██║██████╔╝██║  ██║
██╔═══╝ ██╔══██║╚════██║╚════██║██║███╗██║██║   ██║██╔══██╗██║  ██║
██║     ██║  ██║███████║███████║╚███╔███╔╝╚██████╔╝██║  ██║██████╔╝
╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝ ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═════╝

██████╗ ███████╗ ██████╗ ██████╗ ██╗   ██╗███████╗██████╗
██╔══██╗██╔════╝██╔════╝██╔═══██╗██║   ██║██╔════╝██╔══██╗
██████╔╝█████╗  ██║     ██║   ██║██║   ██║█████╗  ██████╔╝
██╔══██╗██╔══╝  ██║     ██║   ██║╚██╗ ██╔╝██╔══╝  ██╔══██╗
██║  ██║███████╗╚██████╗╚██████╔╝ ╚████╔╝ ███████╗██║  ██║
╚═╝  ╚═╝╚══════╝ ╚═════╝ ╚═════╝  ╚═══╝  ╚══════╝╚═╝  ╚═╝
```

**`PASSW0RD-RECOVER // v1.0.0 // AUTHORIZED PERSONNEL ONLY`**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white&color=0d1117&labelColor=58a6ff)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge&color=0d1117&labelColor=3fb950)](LICENSE)
[![Status](https://img.shields.io/badge/STATUS-OPERATIONAL-brightgreen?style=for-the-badge&color=0d1117&labelColor=3fb950)]()
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS-blue?style=for-the-badge&color=0d1117&labelColor=8b949e)]()

*A multi-threaded, mutation-aware password recovery system for ZIP and PDF archives.*  
*Dark GUI. Modular attack chains. No mercy.*

---

[**DEPLOY**](#-deployment) · [**PROTOCOLS**](#-attack-protocols) · [**SCHEMATICS**](#-system-architecture) · [**INTEL**](#-configuration-reference)

</div>

---

## ◈ SYSTEM OVERVIEW

```
┌─────────────────────────────────────────────────────────────────────┐
│  PASSW0RD-RECOVER  //  INTRUSION ANALYSIS SUITE                     │
│  ─────────────────────────────────────────────────────────────────  │
│  TARGET FORMATS  : ZIP (AES-256 / ZipCrypto)  ·  PDF (all revs.)   │
│  ATTACK VECTORS  : Wordlist · Brute-Force · Cartesian · Hybrid      │
│  MUTATION ENGINE : 9 transform presets  ·  combinatorial chains     │
│  THREADING MODEL : Worker pool  ·  lock-free password queue         │
│  INTERFACE       : Dark GUI  ·  real-time telemetry  ·  log stream  │
└─────────────────────────────────────────────────────────────────────┘
```

PASSW0RD-RECOVER is a local, offline password recovery tool engineered for security researchers and forensic analysts who need to regain access to their own encrypted archives. It chains wordlist loading, combinatorial generation, and mutation transforms into a unified pipeline fed to a configurable thread pool — all surfaced through a terminal-dark Tkinter GUI with live speed telemetry.

---

## ◈ DEPLOYMENT

### Prerequisites

```bash
Python >= 3.8
```

### Install

```bash
git clone https://github.com/yourhandle/passw0rd-recover.git
cd passw0rd-recover

pip install pyzipper pikepdf
```

| Package | Role |
|---|---|
| `pyzipper` | ZIP decryption — classic ZipCrypto **and** AES-256 |
| `pikepdf` | PDF decryption via libqpdf — fast, handles all PDF revisions |

### Launch

```bash
python password_recovery.py
```

> Both packages are optional — the tool will launch and disable the cracker  
> for whichever format is missing, so you can install only what you need.

---

## ◈ ATTACK PROTOCOLS

Four attack modes can be selected from the GUI dropdown. Each feeds the same thread pool.

```
╔══════════════════════════════════════════════════════════════════╗
║  PROTOCOL 01 — SINGLE WORDLIST                                   ║
║                                                                  ║
║  Load a wordlist. Apply a mutation transform to each word.       ║
║  Test every output against the target.                           ║
║                                                                  ║
║  Best for: known password bases, leaked credential lists,        ║
║            custom dictionary attacks.                            ║
╚══════════════════════════════════════════════════════════════════╝

╔══════════════════════════════════════════════════════════════════╗
║  PROTOCOL 02 — WORDLIST + SUFFIX BRUTE                           ║
║                                                                  ║
║  For each word in the list, test it bare — then append every     ║
║  combination of a chosen charset up to N characters.             ║
║                                                                  ║
║  Example: "falcon" → "falcon", "falcon1", "falcon!2", …         ║
║                                                                  ║
║  Best for: base-word + pin, word + year, word + symbol combos.   ║
╚══════════════════════════════════════════════════════════════════╝

╔══════════════════════════════════════════════════════════════════╗
║  PROTOCOL 03 — WORDLIST ✕ WORDLIST (CARTESIAN)                   ║
║                                                                  ║
║  Cross-product of two independent wordlists with an optional     ║
║  separator string inserted between each pair.                    ║
║                                                                  ║
║  Example (sep="-"): ["nova","cyber"] ✕ ["2049","X"]              ║
║           → "nova-2049" · "nova-X" · "cyber-2049" · "cyber-X"   ║
║                                                                  ║
║  Best for: passphrase patterns, compound passwords.              ║
╚══════════════════════════════════════════════════════════════════╝

╔══════════════════════════════════════════════════════════════════╗
║  PROTOCOL 04 — PURE BRUTE-FORCE                                  ║
║                                                                  ║
║  Exhaustive enumeration over a chosen charset from min to max    ║
║  password length. No wordlist required.                          ║
║                                                                  ║
║  Best for: short PINs, numeric codes, known charset constraints. ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## ◈ MUTATION ENGINE

Each wordlist word is passed through a **mutation transform** before testing.  
Select one from the GUI — or choose **All variants** to fan out every transform simultaneously.

| ID | Transform | Example input → output |
|---|---|---|
| `NONE` | No change | `falcon` → `falcon` |
| `LOWER` | Force lowercase | `Falcon` → `falcon` |
| `UPPER` | Force uppercase | `falcon` → `FALCON` |
| `CAPITALIZE` | Title case | `falcon` → `Falcon` |
| `L33T` | Leet substitution | `falcon` → `f4lc0n` |
| `REVERSE` | String reversal | `falcon` → `noclaf` |
| `APPEND_123` | Numeric suffix | `falcon` → `falcon123` |
| `APPEND_YEAR` | Year suffix range | `falcon` → `falcon2023 / 2024 / 2025` |
| `ALL` | All of the above | `falcon` → *(9 variants)* |

---

## ◈ CHARSET PRESETS

For brute-force and suffix modes, pick the search space:

```
  [0]  Lowercase (a-z)          26 symbols
  [1]  Uppercase (A-Z)          26 symbols
  [2]  Digits (0-9)             10 symbols
  [3]  Special (!@#…)           32 symbols
  [4]  Lowercase + Digits       36 symbols
  [5]  Uppercase + Digits       36 symbols
  [6]  Alpha (a-z A-Z)          52 symbols
  [7]  Alphanumeric             62 symbols
  [8]  Full Printable           94 symbols  ← maximum coverage
```

---

## ◈ SYSTEM ARCHITECTURE

```
                      ┌──────────────┐
                      │  TARGET FILE │  ZIP / PDF
                      └──────┬───────┘
                             │
              ┌──────────────▼──────────────┐
              │       GENERATOR PIPELINE     │
              │                              │
              │  Wordlist A ──┐              │
              │  Wordlist B ──┤  Combinator  │
              │  Charset   ───┘      │       │
              │               Mutation Fn    │
              │                      │       │
              └──────────────────────┼───────┘
                                     │
                          ┌──────────▼──────────┐
                          │   PASSWORD  QUEUE    │
                          │   (bounded, thread   │
                          │    safe, lock-free)  │
                          └──────────┬───────────┘
                                     │
              ┌──────────────────────▼───────────────────────┐
              │              WORKER POOL (N threads)          │
              │                                               │
              │   Thread-0  Thread-1  Thread-2  …  Thread-N  │
              │      │          │         │              │    │
              │      └──────────┴────┬────┴──────────────┘   │
              │                      │                        │
              │               try_zip / try_pdf               │
              └──────────────────────┬───────────────────────┘
                                     │
                        ┌────────────▼────────────┐
                        │       RESULT / STOP      │
                        │  found → broadcast stop  │
                        │  not found → exhausted   │
                        └─────────────────────────-┘
```

**Thread model:** a bounded `queue.Queue` decouples the generator from the worker pool. Workers block on `get()` with a short timeout, checking the shared `stop_event` between attempts. First worker to crack the password sets the event — all others drain and exit cleanly. The GUI polls two separate queues (log stream + progress counters) on a 200 ms timer, keeping the interface fully responsive at all speeds.

---

## ◈ CONFIGURATION REFERENCE

| Parameter | Default | Description |
|---|---|---|
| **Target file** | — | Path to the encrypted ZIP or PDF |
| **File type** | Auto-detect | Force ZIP or PDF if extension is ambiguous |
| **Attack mode** | Single wordlist | Protocol 01–04 (see above) |
| **Wordlist A** | — | Primary wordlist path (`.txt`, `.lst`, `.dic`) |
| **Wordlist B** | — | Secondary wordlist for cartesian mode |
| **Separator** | *(empty)* | String inserted between cartesian pairs |
| **Mutation** | None | Transform applied to each wordlist word |
| **Charset** | Digits (0-9) | Search space for brute-force / suffix modes |
| **Min length** | 1 | Shortest brute-force candidate |
| **Max length** | 5 | Longest brute-force candidate |
| **Threads** | CPU count | Worker pool size |

---

## ◈ INTERFACE TELEMETRY

The right panel streams live stats during an attack:

```
  ● Running…                              12,480 pw/s
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Tried          Elapsed        Rate
  1,248,000      100s           12,480/s

  [08:42:11] Starting attack on archive.zip [ZIP]
  [08:42:11] Mode: Wordlist + suffix brute | Threads: 8
  [08:42:11] Trying: 'falcon!3'  [1,248,000 tested @ 12,480/s]
  [08:43:51] ✓ Password found: falcon!3

  Result:  falcon!3                              [Copy]
```

A **Copy** button puts the recovered password directly on the clipboard.

---

## ◈ RECOMMENDED WORDLISTS

The tool is wordlist-agnostic. High-quality public sources:

| List | Notes |
|---|---|
| [rockyou.txt](https://github.com/brannondorsey/naive-hashcat/releases) | 14M passwords from the 2009 RockYou breach |
| [SecLists](https://github.com/danielmiessler/SecLists) | Curated collection for many contexts |
| [Probable-Wordlists](https://github.com/berzerk0/Probable-Wordlists) | Frequency-ranked, great for real passwords |
| Custom | Build from known info about the target — most effective |

---

## ◈ LEGAL NOTICE

```
╔══════════════════════════════════════════════════════════════════╗
║                        ⚠  AUTHORIZED USE ONLY  ⚠                ║
║                                                                  ║
║  This tool is provided for lawful purposes only:                 ║
║    · Recovering access to your own encrypted files               ║
║    · Authorized penetration testing and forensic analysis        ║
║    · Academic research in a controlled environment               ║
║                                                                  ║
║  Unauthorized use against files you do not own or have           ║
║  explicit written permission to test is illegal and              ║
║  unethical. The authors accept no liability for misuse.          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## ◈ CONTRIBUTING

Pull requests are welcome. For major changes open an issue first.  
Bug reports should include OS, Python version, and a minimal reproduction case.

```bash
# dev setup
git clone https://github.com/yourhandle/passw0rd-recover.git
cd passw0rd-recover
pip install pyzipper pikepdf
python password_recovery.py
```

---

## ◈ LICENSE

MIT © 2025 — see [LICENSE](LICENSE) for details.

---

<div align="center">

```
// END OF FILE — PASSW0RD-RECOVER //
// SIGNAL LOST — RECONNECTING …   //
```

*Built for those who forgot, not those who were never meant to know.*

</div>
