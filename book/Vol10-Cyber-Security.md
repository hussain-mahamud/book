# 📘 Volume 10 — Cyber Security

> CIA triad, encryption types, hashing, and OWASP attacks are the exam favorites. Know symmetric vs asymmetric cold, plus the common web attacks and their defenses.

## Table of Contents
1. [Security Fundamentals (CIA)](#1-security-fundamentals-cia)
2. [Authentication & Authorization](#2-authentication--authorization)
3. [JWT, OAuth, SSO](#3-jwt-oauth-sso)
4. [Cryptography: Encryption](#4-cryptography-encryption)
5. [Hashing](#5-hashing)
6. [Digital Signature, PKI, Certificates](#6-digital-signature-pki-certificates)
7. [Web Attacks & OWASP Top 10](#7-web-attacks--owasp-top-10)
8. [Network Security](#8-network-security)
9. [Malware & Other Threats](#9-malware--other-threats)
10. [Chapter Question Bank](#-chapter-question-bank)
11. [Cheat Sheet](#-cheat-sheet)
12. [Revision Notes](#-revision-notes)

---

## 1. Security Fundamentals (CIA)

**CIA Triad** — the three core security goals:
| Goal | Meaning | Ensured by |
|------|---------|-----------|
| **Confidentiality** | Only authorized access | Encryption, access control |
| **Integrity** | Data not tampered | Hashing, checksums, signatures |
| **Availability** | Accessible when needed | Redundancy, backups, DDoS protection |

**Extended (AAA + more):** Authentication, Authorization, Accounting, Non-repudiation.
- **Non-repudiation** — sender can't deny sending (via digital signatures).

**Threat vs Vulnerability vs Risk vs Attack:**
- **Vulnerability** — a weakness. **Threat** — potential danger. **Risk** — likelihood × impact. **Attack** — an actual exploit.

---

## 2. Authentication & Authorization

- **Authentication** — verifying *who you are* (login). **Authorization** — verifying *what you can do* (permissions).

**Authentication factors:**
1. **Something you know** — password, PIN.
2. **Something you have** — OTP token, phone, smart card.
3. **Something you are** — biometrics (fingerprint, face).
- **MFA / 2FA** — combine ≥2 factors (stronger).

**Access control models:** DAC (owner decides), MAC (system-enforced labels), **RBAC** (role-based), ABAC (attribute-based).

> **Exam:** Authentication ≠ Authorization. AuthN = identity; AuthZ = permissions.

---

## 3. JWT, OAuth, SSO

- **Session vs Token auth:** sessions store state server-side (cookie holds session ID); tokens (JWT) are stateless.
- **JWT (JSON Web Token):** `header.payload.signature` (Base64). Self-contained, signed; used for stateless authentication. **Signed, not encrypted by default** (don't store secrets in payload).
- **OAuth 2.0** — authorization framework for **delegated access** ("Login with Google"); issues access tokens, doesn't share passwords.
- **OpenID Connect** — authentication layer on top of OAuth 2.0.
- **SSO (Single Sign-On)** — one login for multiple apps (SAML, OIDC).

---

## 4. Cryptography: Encryption

Encryption converts **plaintext → ciphertext** to protect confidentiality.

| Type | Keys | Speed | Examples | Use |
|------|------|-------|----------|-----|
| **Symmetric** | Same key for encrypt & decrypt | Fast | **AES**, DES, 3DES, Blowfish, RC4 | Bulk data |
| **Asymmetric** | Public + private key pair | Slow | **RSA**, ECC, Diffie-Hellman | Key exchange, signatures |

**Symmetric:** one shared secret key. Problem = **key distribution**. AES (128/192/256-bit) is the modern standard (block cipher).

**Asymmetric (Public-key):** encrypt with public key → decrypt with private key (confidentiality); or sign with private → verify with public (authenticity). RSA relies on the difficulty of factoring large primes.

**Hybrid (TLS/HTTPS):** use asymmetric to exchange a symmetric session key, then symmetric for speed.

> **Exam gold:** Symmetric = **one shared key, fast** (AES); Asymmetric = **key pair, slow** (RSA). HTTPS uses **both** (asymmetric to share a symmetric key).

**Block vs Stream cipher:** block encrypts fixed-size blocks (AES); stream encrypts bit/byte by byte (RC4).

---

## 5. Hashing

A **hash function** maps data → a fixed-size digest. **One-way** (irreversible), deterministic.

**Properties:** deterministic, fast, **one-way**, collision-resistant, avalanche effect (small input change → big output change).
**Algorithms:** MD5 (128-bit, **broken**), SHA-1 (broken), **SHA-256/SHA-512** (secure), bcrypt/scrypt/Argon2 (password hashing, slow by design).

**Encryption vs Hashing:**
| Encryption | Hashing |
|------------|---------|
| Reversible (with key) | One-way (irreversible) |
| For confidentiality | For integrity / passwords |
| Output varies with key | Fixed-size digest |

- **Salt** — random data added to a password before hashing to prevent **rainbow-table** attacks.
- **HMAC** — hash + secret key for message authentication.

> **Exam:** Passwords should be **hashed (with salt)**, never encrypted or stored plaintext. MD5/SHA-1 are insecure; use SHA-256+ or bcrypt.

---

## 6. Digital Signature, PKI, Certificates

- **Digital Signature:** sender hashes the message, encrypts the hash with their **private key**. Receiver decrypts with the sender's **public key** and compares hashes. Provides **integrity + authentication + non-repudiation**.
- **PKI (Public Key Infrastructure):** framework of keys, certificates, and **CAs (Certificate Authorities)** managing public-key trust.
- **Digital Certificate (X.509):** binds a public key to an identity, signed by a CA (used in HTTPS/TLS).
- **SSL/TLS:** protocols securing data in transit (HTTPS). TLS handshake exchanges keys and establishes an encrypted channel.

---

## 7. Web Attacks & OWASP Top 10

| Attack | Description | Defense |
|--------|-------------|---------|
| **SQL Injection** | Malicious SQL via input | Parameterized queries, input validation |
| **XSS (Cross-Site Scripting)** | Inject malicious JS into pages | Output encoding, CSP, sanitize input |
| **CSRF (Cross-Site Request Forgery)** | Trick user's browser into unwanted requests | CSRF tokens, SameSite cookies |
| **Broken Authentication** | Weak login/session | MFA, secure session handling |
| **Sensitive Data Exposure** | Unprotected data | Encryption (TLS + at rest) |
| **Broken Access Control** | Improper permissions | Enforce least privilege |
| **Security Misconfiguration** | Default/weak configs | Harden, patch |
| **Insecure Deserialization** | Untrusted object data | Validate/avoid |
| **Known Vulnerable Components** | Outdated libraries | Update dependencies |
| **Insufficient Logging/Monitoring** | No detection | Log & alert |

**Other attacks:** **DoS/DDoS** (flood to exhaust resources), **MITM (Man-in-the-Middle)**, phishing, brute force, **Zero-day**, session hijacking, clickjacking, DNS spoofing, privilege escalation.

> **Exam:** SQLi → parameterized queries; XSS → output encoding/sanitization; CSRF → tokens. Know the difference: XSS runs scripts in the victim's browser; CSRF abuses an authenticated session.

---

## 8. Network Security

- **Firewall** — filters traffic by rules (see Vol 8). **IDS/IPS** — detect / prevent intrusions.
- **VPN** — encrypted tunnel (IPsec, SSL VPN).
- **WAF (Web Application Firewall)** — protects web apps (blocks SQLi/XSS).
- **Security principles:** **least privilege**, defense in depth, zero trust, fail-safe defaults.
- **DMZ** — a buffer subnet exposing public services while protecting the internal network.

---

## 9. Malware & Other Threats

| Malware | Behavior |
|---------|----------|
| **Virus** | Attaches to files, needs a host, spreads on execution |
| **Worm** | Self-replicates across networks (no host needed) |
| **Trojan** | Disguised as legit software |
| **Ransomware** | Encrypts data, demands payment |
| **Spyware** | Secretly gathers info |
| **Adware** | Unwanted ads |
| **Rootkit** | Hides deep in the system |
| **Keylogger** | Records keystrokes |
| **Botnet** | Network of compromised machines (used for DDoS) |

**Defense:** antivirus, patches/updates, firewalls, backups, user training, principle of least privilege, strong passwords + MFA.

---

# 📝 Chapter Question Bank

## ✅ 40 Multiple Choice Questions
1. CIA triad = ? → **Confidentiality, Integrity, Availability.**
2. Encryption ensures? → **Confidentiality.**
3. Hashing ensures? → **Integrity.**
4. Backups/redundancy ensure? → **Availability.**
5. "Sender can't deny sending" is? → **Non-repudiation.**
6. Authentication verifies? → **Identity.**
7. Authorization verifies? → **Permissions.**
8. Fingerprint is which factor? → **Something you are.**
9. Combining 2+ factors is? → **MFA/2FA.**
10. Same key for encrypt/decrypt? → **Symmetric.**
11. Public/private key pair? → **Asymmetric.**
12. Fast bulk encryption standard? → **AES.**
13. RSA is? → **Asymmetric.**
14. HTTPS uses? → **Both symmetric & asymmetric.**
15. Which is one-way/irreversible? → **Hashing.**
16. Insecure hash algorithm? → **MD5 / SHA-1.**
17. Random data added before hashing? → **Salt.**
18. Passwords should be? → **Hashed with salt.**
19. Digital signature signed with? → **Sender's private key.**
20. Verified with? → **Sender's public key.**
21. CA issues? → **Digital certificates.**
22. X.509 is a? → **Certificate standard.**
23. SQL injection defense? → **Parameterized queries.**
24. XSS injects? → **Malicious JavaScript.**
25. XSS defense? → **Output encoding/sanitization.**
26. CSRF defense? → **CSRF tokens / SameSite cookies.**
27. Flooding to exhaust resources? → **DoS/DDoS.**
28. Intercepting communication? → **MITM.**
29. Encrypts files for ransom? → **Ransomware.**
30. Self-replicates over networks? → **Worm.**
31. Needs a host file? → **Virus.**
32. Disguised as legit software? → **Trojan.**
33. Records keystrokes? → **Keylogger.**
34. Network of bots? → **Botnet.**
35. JWT structure? → **header.payload.signature.**
36. "Login with Google" uses? → **OAuth.**
37. One login for many apps? → **SSO.**
38. Least privilege means? → **Minimum needed access.**
39. WAF protects? → **Web applications.**
40. Unknown/unpatched exploit? → **Zero-day.**

## ✍️ 15 Short Questions
1. Explain the CIA triad.
2. Threat vs vulnerability vs risk vs attack.
3. Authentication vs authorization; the 3 factors.
4. Symmetric vs asymmetric encryption.
5. How does HTTPS use both?
6. Encryption vs hashing.
7. Why salt passwords? What are rainbow tables?
8. How does a digital signature work?
9. What is PKI and a CA?
10. Explain SQL injection and its defense.
11. XSS vs CSRF.
12. DoS vs DDoS vs MITM.
13. Virus vs worm vs trojan.
14. What is JWT / OAuth / SSO?
15. List the OWASP Top 10 (names).

## 🧾 8 Long Questions
1. Explain the CIA triad and extended goals with examples.
2. Explain authentication, authorization, factors, and access-control models.
3. Explain cryptography: symmetric vs asymmetric, AES, RSA, hybrid, block/stream.
4. Explain hashing, salting, HMAC, and password storage best practices.
5. Explain digital signatures, PKI, certificates, and TLS.
6. Explain OWASP Top 10 attacks with defenses.
7. Explain network security devices and principles (least privilege, defense in depth).
8. Explain malware types and defense strategies.

## 🎤 15 Viva Questions (answers)
1. **CIA?** Confidentiality, Integrity, Availability.
2. **AuthN vs AuthZ?** Identity vs permissions.
3. **Symmetric vs asymmetric?** Same key/fast vs key-pair/slow.
4. **AES vs RSA?** Symmetric bulk vs asymmetric key-exchange/signature.
5. **HTTPS encryption?** Hybrid — asymmetric to share symmetric key.
6. **Hashing vs encryption?** One-way vs reversible.
7. **Salt purpose?** Defeat rainbow tables.
8. **Store passwords how?** Hashed + salted (bcrypt/SHA-256).
9. **Digital signature keys?** Sign private, verify public.
10. **Non-repudiation?** Can't deny sending (signatures).
11. **SQLi defense?** Parameterized queries.
12. **XSS vs CSRF?** Script injection vs forged authenticated request.
13. **DDoS?** Distributed flooding attack.
14. **Virus vs worm?** Needs host vs self-spreading.
15. **OAuth?** Delegated authorization framework.

## 💻 Practical Exercises
1. Write a parameterized SQL query to prevent injection.
2. Hash a password with salt (bcrypt/SHA-256) in any language.
3. Explain the TLS handshake steps.
4. Identify the attack type from given scenarios.
5. Decode a JWT (header.payload) and explain each part.

## 🧩 Interview Questions
- Why is symmetric encryption used for bulk data despite the key-distribution problem?
- How would you securely store user passwords?
- Explain the difference between hashing and encryption to a non-technical manager.
- How does HTTPS protect against MITM?
- Walk through preventing SQL injection and XSS in a web app.

---

# 📄 Cheat Sheet
```
CIA: Confidentiality(encryption) Integrity(hash) Availability(backup/redundancy)
+ Authentication, Authorization, Non-repudiation
AuthN(identity) vs AuthZ(permissions); factors: know/have/are; MFA
ENCRYPTION: Symmetric(1 key,fast,AES/DES) Asymmetric(key-pair,slow,RSA/ECC)
  HTTPS=hybrid (asym shares sym key); block(AES) vs stream(RC4)
HASHING: one-way, fixed size (MD5/SHA1 broken; SHA-256+, bcrypt for pw)
  SALT defeats rainbow tables; HMAC=hash+key
ENC vs HASH: reversible vs one-way
DIGITAL SIG: sign=private key, verify=public key → integrity+auth+non-repudiation
PKI: CA issues X.509 certs; TLS/SSL secures transit
ATTACKS: SQLi(parameterized), XSS(encode/sanitize,runs JS), CSRF(tokens,forged req)
  DoS/DDoS(flood) MITM(intercept) phishing brute-force zero-day
MALWARE: virus(host) worm(self-spread) trojan(disguise) ransomware(encrypt)
  spyware keylogger rootkit botnet(DDoS)
AUTH TOKENS: JWT(header.payload.signature,stateless) OAuth(delegated) SSO(one login)
PRINCIPLES: least privilege, defense in depth, zero trust; WAF, DMZ, firewall, IDS/IPS
```

# 🔁 Revision Notes
- CIA triad + which mechanism ensures each.
- AuthN(identity) vs AuthZ(permissions); 3 factors + MFA.
- Symmetric(AES, 1 key, fast) vs Asymmetric(RSA, key pair, slow); HTTPS = hybrid.
- Hashing = one-way; salt passwords; MD5/SHA-1 broken.
- Digital signature: sign with private, verify with public → non-repudiation.
- SQLi/XSS/CSRF definitions + defenses (guaranteed question).
- Virus vs worm vs trojan vs ransomware.
- JWT/OAuth/SSO; least privilege & defense in depth.

---
*End of Volume 10. Next: Volume 11 — Web Technologies.*
