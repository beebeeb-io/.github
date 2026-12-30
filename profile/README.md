<p align="center">
  <a href="https://beebeeb.io"><img src="https://beebeeb.io/assets/beebeeb-logo.png" alt="beebeeb" width="260" /></a>
</p>

<h3 align="center">Storage that can't be read — not even by us.</h3>

<p align="center">
  End-to-end encrypted cloud storage. Zero-knowledge by architecture.<br/>
  Built in Europe. Governed by EU law. Open source.
</p>

<p align="center">
  <a href="https://beebeeb.io"><img src="https://img.shields.io/badge/website-beebeeb.io-f5b800.svg" alt="Website" /></a>
  &nbsp;
  <a href="https://github.com/beebeeb-io/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/security-policy-555.svg" alt="Security policy" /></a>
</p>

<p align="center">
  <a href="https://beebeeb.io">Website</a> &nbsp;·&nbsp; <a href="https://beebeeb.io/security">Security</a> &nbsp;·&nbsp; <a href="https://beebeeb.io/docs">Docs</a> &nbsp;·&nbsp; <a href="https://beebeeb.io/pricing">Pricing</a>
</p>

---

### What we build

Beebeeb encrypts your files **on your device** before they leave it. Our servers store opaque ciphertext blobs — we can't read your data, we can't read your filenames, and we can't help you if you lose your recovery phrase. That's the point.

Every client app is open source. Read the code, compile it yourself, audit our cryptography. We earn trust — we don't ask for it.

### How this is built

We are two founders, and we build Beebeeb with AI coding agents. The agents write most of the
code; we specify the work, review every diff, run the tests and decide what ships. Every commit in
our public repositories is merged by one of us, and the history is public, which is why it shows
one author and some very large days.

Beebeeb has not had an independent security audit yet. The web, desktop, iOS and CLI apps and the
encryption core are open source, so you can review the code yourself; the server is closed source.
Beebeeb has no investors and is paid for from our own savings and income, and so far that money has
gone into building Beebeeb, not into an audit. We understand if you want an audit before you trust us.

### Repositories

| Repository | What it does | Language |
|------------|-------------|----------|
| **[core](https://github.com/beebeeb-io/core)** | Cryptographic core — AES-256-GCM, Argon2id, HKDF, BIP39 recovery, sync engine, WASM bindings | Rust |
| **[web](https://github.com/beebeeb-io/web)** | Web client — encrypted file management in your browser | TypeScript |
| **[cli](https://github.com/beebeeb-io/cli)** | `bb` — your vault from the terminal | Rust |
| **[mobile](https://github.com/beebeeb-io/mobile)** | iOS and Android app | TypeScript |
| **[pass](https://github.com/beebeeb-io/pass)** | Password and secrets manager — logins, notes, cards, SSH keys and server secrets, end-to-end encrypted | Rust / TypeScript / Swift |
| **[2fa](https://github.com/beebeeb-io/2fa)** | Codes for two-factor sign-in, on iPhone and Android, encrypted on your phone | Swift / Kotlin |
| **[apple-kit](https://github.com/beebeeb-io/apple-kit)** | The shared look and account screens of our newer apps on iPhone and Mac | Swift |
| **[desktop](https://github.com/beebeeb-io/desktop)** | Desktop sync for macOS, Windows, and Linux | Swift / Rust |

### How the encryption works

```mermaid
flowchart LR
    subgraph device["Your device"]
        R[Recovery phrase<br/>128-bit entropy] -->|Argon2id| B[Master key]
        P[Password] -->|wraps, on this device| B
        B -->|HKDF + file ID| C[Per-file key]
        C -->|AES-256-GCM| D[Ciphertext]
    end

    P -->|OPAQUE login| E

    D -->|TLS 1.3| E

    subgraph server["Our servers"]
        E[Encrypted blobs]
        F[We see nothing]
    end

    style device fill:#fef7e0,stroke:#b8860b,color:#2a2520
    style server fill:#f5f2ed,stroke:#e6e0d6,color:#7d7770
    style B fill:#f5b800,stroke:#b8860b,color:#2a2520
    style E fill:#e6e0d6,stroke:#d9d1c4,color:#7d7770
```

The recovery phrase is the master secret: the master key is derived from it, not from your password. Your password signs you in through OPAQUE, so the server never learns it, and it locks the master key on your device. If you lose both your password and your recovery phrase, the data is gone.

No backdoors. No key escrow. No master decryption capability. If we are subpoenaed, we hand over encrypted garbage — and that's by design.

### The four promises

1. **Zero-knowledge** — We will never add a backdoor, key escrow, or decryption capability.
2. **EU-only infrastructure** — stored in Falkenstein, Germany, under EU law. No US subprocessors.
3. **No telemetry** — No analytics SDKs, no crash reports unless you opt in.
4. **Acquired? Open-sourced** — If we're ever acquired or shut down, all client apps become public domain within 30 days.

### Who we are

Two brothers from Wijchen, Netherlands. We built the storage product every European SMB needs but nobody was making honestly.

Beebeeb is engineered with AI coding agents under our review; not yet externally audited. Every commit is merged by one of us, and the agents' `Co-Authored-By` trailers stay in the history.

**Initlabs B.V.** · KvK 95157565 · Wijchen, Netherlands · Bootstrapped

---

<p align="center">
  <a href="https://beebeeb.io/bug-bounty">Bug bounty</a> &nbsp;·&nbsp; <a href="https://status.beebeeb.io">Status</a> &nbsp;·&nbsp; <a href="mailto:contact@beebeeb.io">Contact</a>
</p>
