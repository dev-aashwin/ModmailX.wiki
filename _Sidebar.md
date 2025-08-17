# Security Policy Updated in Aug 17, 2025

## Supported Versions
We release patches for security vulnerabilities on the latest stable release.  
Older versions may not receive security updates.

| Version | Supported          |
| ------- | ------------------ |
| 1.x     | ✅ (latest)        |
| < 1.0   | ❌                 |

---

## Reporting a Vulnerability
If you discover a security vulnerability in **XShield**, please **do not open a public issue**.  

Instead, report it responsibly by emailing:

📧 **your-email@example.com** (replace with your real email or security contact)

We will:
1. Acknowledge receipt of your report within **48 hours**.
2. Provide a status update within **5 days**.
3. Work on a fix and release a patched version as quickly as possible.

---

## Best Practices for Users
To stay secure:
- Always run the **latest release** of XShield.
- Keep your **Node.js** and **PostgreSQL** versions updated.
- Use **strong bot tokens** and never commit `.env` secrets to the repo.
- Host on trusted platforms (e.g., Railway, Docker, VPS you control).

---

## Supply Chain Security
This project follows the [OpenSSF SLSA](https://slsa.dev) framework.  
Each release is built in GitHub Actions and comes with a **SLSA Level 3 provenance file**, so users can verify that the artifacts are authentic and unmodified.