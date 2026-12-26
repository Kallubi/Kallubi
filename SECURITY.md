# Security Policy — Kallubi

This repository is the public profile of the **Kallubi** projects for Bitcoin SV (BSV): the Kallubi BSV Wallet (Windows, Linux, macOS, Android), the Kallubi BSV Explorer, the Kallubi Pay Button, Kallubi Site Check, Kallubi AI Hub and WordSV. This document explains how to report a security problem that affects any of these projects.

---

## Reporting a Vulnerability

Please report security problems **privately** and give the maintainer reasonable time to fix them before publishing details. Please do **not** open a public issue for a security problem.

### Preferred: GitHub Private Vulnerability Reporting

1. Open the repository of the affected project (see the list in [README.md](README.md)).
2. Go to its **Security** tab.
3. Click **Report a vulnerability**.
4. Fill in the form with a clear description, reproduction steps and an impact assessment.

This keeps the report private until a fix is released.

### Alternative: Email

Send your report to:

```
Kallubi@proton.me
```

Use a subject line that names the affected project, for example:

```
Kallubi Wallet security
```

Include as much detail as possible: affected project and version, platform, reproduction steps and potential impact.

### Security Policy Reference

The canonical security contact information is published at:

```
https://kallubi-bsv-explorer.de/.well-known/security.txt
```

Each project repository also has its own `SECURITY.md` with project-specific scope. Preferred languages for communication: **German** and **English**.

There is no bug bounty at this stage.

---

## Seed & Private Key Safety Rules

Kallubi Wallet is non-custodial. No server, no third party and no intermediary ever holds your keys. This means **you alone** are responsible for protecting them.

- **Never** send your 12-word recovery phrase, private keys or any funded wallet data to anyone — not via email, not via chat, not in a bug report and not in a vulnerability disclosure.
- If a security issue involves key handling, **create a fresh wallet with a small amount of test funds** and use only that data.
- Never paste your seed or keys into any tool, website or form unless you have independently verified that it is safe.
- Keep your recovery phrase offline, written on paper or stored on another physical medium, in a secure location.

---

## Verify Official Downloads

Only download Kallubi software from the official download page or from the official GitHub releases of the Kallubi projects. Every official wallet release is accompanied by a `SHA256SUMS.txt` file.

- Download page: <https://kallubi-bsv-explorer.de/?tool=wallet>
- Checksums: <https://kallubi-bsv-explorer.de/downloads/SHA256SUMS.txt>

### Linux

```bash
sha256sum -c SHA256SUMS.txt
```

### macOS

```bash
shasum -a 256 <filename>
```

### Windows (PowerShell)

```powershell
Get-FileHash <filename> -Algorithm SHA256
```

A mismatch means the file is corrupted or has been tampered with — do not install it.

---

## Out of Scope

- Phishing, impersonation or fake websites and downloads that copy the Kallubi name. Please still tell us about them by email so that users can be warned.
- Social engineering of users or of the maintainer.
- Findings that require a compromised operating system, root access or physical access to an unlocked device.
- Vulnerabilities in third-party services or dependencies that are already public (please report those upstream).

---

## License and Disclaimer

The Kallubi projects are released under the **Apache License 2.0**. The software is provided **"as is", without warranty of any kind**. Nothing published by Kallubi constitutes financial, legal or investment advice.

---

## Contact

| Channel | Details |
|---|---|
| Email | `Kallubi@proton.me` |
| Security policy | `https://kallubi-bsv-explorer.de/.well-known/security.txt` |
| Website & downloads | `https://kallubi-bsv-explorer.de` |
| Preferred languages | German, English |
