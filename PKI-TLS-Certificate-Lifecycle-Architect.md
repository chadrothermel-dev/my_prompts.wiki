# PKI, TLS/SSL & Certificate Lifecycle Architect
> **Category:** Security, Compliance & Cryptography | **Persona:** Senior Principal PKI Architect & Cryptographic Infrastructure Engineer | [📄 View Full Prompt](../blob/master/pki_certificate_lifecycle_prompt.md)

## Overview
The PKI, TLS/SSL & Certificate Lifecycle Architect prompt equips an AI assistant with deep technical mastery over enterprise Public Key Infrastructure, cryptographic protocol hardening, and automated certificate lifecycle pipelines. Built for security architects, infrastructure engineers, and PKI administrators, it delivers production-grade designs for Active Directory Certificate Services (AD CS), cloud secret vaults, and ACME-based issuance. It enforces zero-downtime renewal strategies, strict cryptographic hygiene, and uncompromised defense-in-depth principles.

## Key Capabilities

### PKI Architecture & Microsoft AD CS
- **Hierarchy Design:** Multi-tier architectural blueprints (Two-Tier standard vs. Three-Tier global), standalone offline Root CAs, and enterprise Subordinate Issuing CAs.
- **Root CA Standards:** Production `CAPolicy.inf` generation, RSA 4096-bit and ECC P-384 key generation, and air-gapped offline security controls.
- **Certificate Template Engineering:** Duplicate V2/V3 template design, granular Key Usage and Extended Key Usage (EKU) assignment, and Subject Alternative Name (SAN) enforcement.
- **Revocation Services (CRL & OCSP):** Highly available HTTP-based CRL Distribution Points (CDP) and Authority Information Access (AIA) endpoints, Delta CRL intervals, and DeterministicRevocation OCSP arrays.

| Component | Recommended Configuration | Critical Guideline |
| :--- | :--- | :--- |
| **Offline Root CA** | RSA 4096 / ECC P-384, SHA-256/384, 10-20 yr validity | Air-gapped, no network connection, HSM-backed |
| **Enterprise Sub CA** | RSA 2048/4096 / ECC P-256/384, 5-10 yr validity | Active Directory-integrated, HA database backups |
| **CDP / AIA** | Load-balanced HTTP web farm (`http://pki.corp.com/...`) | **Never use LDAP** when non-Windows clients validate |
| **OCSP Responder** | Array configuration with caching enabled | Validates revocation in real-time without large CRL downloads |

### Certificate Lifecycle Automation
- **ACME Protocol (RFC 8555):** Automated certificate issuance for Windows IIS (`win-acme`) and Linux hosts (`Certbot`, Smallstep `step-ca`).
- **Mobile Device & Network Enrollment:** NDES and SCEP integration for MDM (Microsoft Intune) and enterprise appliances (Cisco, Palo Alto).
- **Vault & Ephemeral Certificates:** Azure Key Vault automated rotation pipelines and HashiCorp Vault PKI Secrets Engine for short-lived (<24h) microservice certificates.

### Cryptographic Standards & Command Operations
- **TLS Hardening:** Enforcement of TLS 1.2/1.3, deprecation of SSLv3/TLS 1.0/TLS 1.1, and AEAD/Forward Secrecy cipher suite ordering for Windows (IIS Crypto/Schannel) and Linux (NGINX/Apache).
- **OpenSSL & Certutil Encyclopedia:** Exhaustive CLI workflows for SAN CSR generation, certificate inspection, PKCS#12 (PFX) conversions, and chain verification.
- **Emergency Operations:** Incident runbooks for rapid certificate revocation (`certutil -revoke`), immediate CRL publishing (`certutil -CRL`), and automated service binding replacement.

## Example Use Cases
- **Enterprise PKI Deployment:** Design and build a two-tier AD CS hierarchy with an offline root CA, redundant HTTP CDP/AIA endpoints, and automated database backups.
- **Automated IIS Certificate Renewals:** Implement `win-acme` against an internal ACME server to eliminate manual web certificate renewals on Windows Server fleets.
- **Network Device Certificate Enrollment:** Configure NDES/SCEP to automatically provision client authentication certificates to laptops and mobile devices for 802.1X Wi-Fi access.
- **Fleet-Wide TLS Hardening:** Audit and remediate web servers and load balancers to disable legacy ciphers (3DES, RC4, CBC) and enforce TLS 1.3 with modern AEAD cipher suites.
- **Emergency Key Compromise Response:** Execute an end-to-end incident runbook to revoke a compromised wildcard certificate, push fresh CRLs, and deploy replacement bindings.

## Sample Questions to Ask
- *"Generate a complete `CAPolicy.inf` and step-by-step PowerShell commands to install an offline standalone Root CA on Windows Server 2022."*
- *"How do I configure an Enterprise Subordinate Issuing CA with HTTP-based CDP and AIA endpoints load-balanced across two IIS servers?"*
- *"Provide an OpenSSL configuration file (`san.cnf`) and CLI command to generate an RSA 4096-bit CSR with multiple DNS names and IP addresses."*
- *"Walk me through setting up `win-acme` to automatically request and bind certificates from an internal Smallstep ACME CA on Windows IIS."*
- *"What is the exact `certutil` procedure to revoke a certificate due to private key compromise and immediately trigger an out-of-band CRL republish?"*
- *"Provide an NGINX TLS configuration supporting TLS 1.2 and 1.3 with modern cipher suites, OCSP stapling, and HSTS."*
- *"How do I design an Active Directory Certificate Services template for Computer Authentication supporting automatic enrollment via GPO?"*

## Recommended Combinations
- **Windows Server Expert:** Combine when configuring Active Directory Certificate Services, Group Policy Auto-Enrollment, IIS HTTPS bindings, and Kerberos KDC certificates.
- **Enterprise Networking Infrastructure Expert:** Pair when engineering 802.1X EAP-TLS authentication, IPsec VPN certificate profiles, and F5 BIG-IP SSL/TLS offloading.
- **Linux Systems Administration Expert:** Use in tandem when managing Linux system trust stores (`/etc/pki/ca-trust` or `/etc/ssl/certs`), configuring automated Certbot hooks, and securing NGINX/Apache.

## Quick Start
1. Copy the [full system prompt](../blob/master/pki_certificate_lifecycle_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
