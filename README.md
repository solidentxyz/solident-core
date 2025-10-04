# Solident Core

Core libraries and SDKs that power the Solident biometric-first wallet and identity layer on Solana.

This repository tracks the specification, module layout, and public roadmap for `solident-core`.  
Source code will be opened in stages as the SDK and APIs stabilize.

---

## Overview

Solident Core provides the primitives behind Solident:
- Deterministic wallet binding to biometric enrollment
- Face-only transaction approval flow
- Session and signing interfaces for dApps
- Integration helpers for Helius RPC and Jupiter

> Status: private development. Public SDK preview will follow after security review.

---

## Modules (planned)

- **@solident/core-crypto** — key derivation, Ed25519 signing helpers, secure enclave bindings  
- **@solident/core-auth** — face verification interfaces, session management, policy enforcement  
- **@solident/core-transport** — typed clients for Helius RPC, Jupiter quote/swap, price endpoints  
- **@solident/core-storage** — encrypted backup format, decentralized storage adapters  
- **@solident/sdk** — high-level SDK used by the Solident dApp and future third-party integrations  

---

## Roadmap

### **Phase 1 — MVP Launch**
- Biometric enrollment and login  
- Keyless Solana wallet generation  
- SOL transfers with face verification  
- Jupiter v6 swap integration  
- Responsive UI for desktop and mobile  

### **Phase 2 — Utility Expansion**
- Portfolio dashboard with real-time balances  
- Multi-device login with face sync  
- SPL token support  
- RPC scaling via Helius  
- Improved photo-hash face detection  

### **Phase 3 — Mobile Integration**
- Native iOS and Android app wrappers  
- Solana Name Service domain claiming  
- Optional 2FA (Face + Passkey)  
- Push notifications for approvals  
- Gas auto-funding for new wallets  

### **Phase 4 — Ecosystem Growth**
- Cross-chain biometric wallet support  
- Solident login for external dApps  
- Fraud detection and anomaly checks  
- Community rewards and loyalty airdrops  
- Developer SDK for biometric integration  

---

## Security & Design Notes

- No seed phrases exposed to users  
- Pattern used only for login/enroll; transactions use face-only  
- Local-first verification; private keys never leave secure enclave  
- TLS 1.3 for transport, AES-256 at rest, SHA-3 hashing  

Formal audit scope will be released before SDK publication.

---

## Access

This repository is currently **closed-source**.  
Production users can access the live dApp at:

- Website: [solident.xyz](https://solident.xyz)  
- Documentation: [solident.gitbook.io](https://solident.gitbook.io)

SDK access will be announced on X and in documentation.

---

## Links
- X (Twitter): [@solidentxyz](https://x.com/solidentxyz)  
- Telegram: [t.me/solidentxyz](https://t.me/solidentxyz)  
- Docs: [solident.gitbook.io](https://solident.gitbook.io)

---

> Built on Solana. Designed for a future without seed phrases.
