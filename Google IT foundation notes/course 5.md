# 🔐 Course 5: IT Security Foundations

> Core security concepts across threats, cryptography, identity, networks, and system hardening.

## 🔺 The Security Goals: CIA Triad

| Goal | Meaning | Example control |
| --- | --- | --- |
| **Confidentiality** | Only authorized people can access information. | Encryption and access permissions. |
| **Integrity** | Information remains accurate and is changed only in authorized ways. | Hash checks, signatures, and change controls. |
| **Availability** | Systems and information are accessible when needed. | Redundancy, tested backups, and recovery plans. |

## ⚠️ Threats and Attacks

| Threat | What it means | Defensive starting point |
| --- | --- | --- |
| **Virus** | Malicious code that attaches to a host file or program and spreads when it runs. | Use trusted software sources, endpoint protection, and timely updates. |
| **Trojan** | Malware disguised as legitimate software or a file. | Verify the source and avoid unexpected attachments or downloads. |
| **Ransomware** | Malware that can encrypt or otherwise deny access to data and demand payment. | Maintain tested offline or isolated backups, patch systems, and limit access. |
| **Phishing** | A deceptive message designed to get someone to disclose information or take an unsafe action. | Verify the request through a trusted channel; report suspicious messages. |
| **Insider threat** | Risk caused by someone with legitimate access, intentionally or by mistake. | Apply least privilege, monitor access appropriately, and have clear reporting paths. |

An **attack vector** is the route or method used to reach a target. **Impact analysis** asks what systems, data, people, and services could be affected if an attack succeeds.

## 🔐 Cryptography and Trust

| Concept | Main purpose | Key idea |
| --- | --- | --- |
| **Symmetric encryption** | Protects data confidentiality. | The same secret key encrypts and decrypts; AES is a common algorithm. |
| **Public-key cryptography** | Supports key establishment and digital signatures. | A public/private key pair is used; protocols combine it with symmetric encryption for efficiency. |
| **Hashing** | Produces a fixed-length digest for integrity checks. | A hash is not encryption and is not meant to be reversed. Passwords should use purpose-built salted password hashing. |
| **Digital signature** | Helps verify that data was signed by the holder of a private key and was not altered. | Verification uses the corresponding public key. |
| **PKI** | Manages certificates and trust relationships for public keys. | Certificate authorities bind identities to public keys under defined policies. |
| **TLS** | Protects network connections such as HTTPS. | It typically authenticates the server and establishes protected communication; client certificates can be used when client authentication is needed. |

## 🛡️ The AAA Framework

| Function | Question it answers | Example |
| --- | --- | --- |
| **Authentication** | Who are you? | Sign in with a password and a second factor. |
| **Authorization** | What are you allowed to do? | A role can read a folder but cannot change its permissions. |
| **Accounting** | What actions were taken? | Logs record sign-ins and access events for review. |

Use **least privilege**: grant only the access needed for a task, and remove it when it is no longer needed. **MFA** combines different factor types (something you know, have, or are); two passwords alone are not two different factors.

## 🌐 Network Security Controls

| Control | Role |
| --- | --- |
| **Firewall / ACL** | Allows or blocks traffic according to configured rules. |
| **IDS** | Detects activity that matches suspicious patterns and raises alerts. |
| **IPS** | Inspects traffic and can block activity inline. |
| **VPN** | Creates an encrypted tunnel over an untrusted network; it does not make an endpoint automatically safe. |
| **WPA3** | A modern Wi-Fi security protocol; use the strongest mode supported by the access point and client devices. |
| **Endpoint protection / EDR** | Helps detect and investigate activity on computers and servers. |

## 🏗️ System and Application Hardening

Hardening reduces the ways a system can be misused:

1. Keep the operating system and applications patched.
2. Remove or disable services that are not needed.
3. Use unique accounts and least privilege; protect administrative access with MFA where available.
4. Enable host firewalls and appropriate endpoint protection.
5. Back up important data and test restoration.
6. Review logs and verify that changes work as intended.

```mermaid
flowchart LR
    P[Prepare and back up] --> U[Update]
    U --> L[Limit accounts and services]
    L --> C[Configure firewall and protection]
    C --> V[Verify and document]
    V --> M[Monitor and maintain]
```

## 🚨 Incident Response: A Basic Cycle

**Prepare → Detect and analyze → Contain → Eradicate → Recover → Learn.** Preserve relevant evidence, follow the organization's reporting process, and document decisions. The exact response depends on the incident and the organization's plan.

### 🧪 Suggested Practice: Harden a Disposable Test VM

In a VM you can safely reset, record its starting configuration, apply available updates, review user privileges, disable one unnecessary service, check the firewall, and confirm the change. Keep notes on what you changed and how you verified it. Do not describe this exercise as completed until you have actually done it.

## ✅ Key Takeaways

- Security uses layers of controls to protect confidentiality, integrity, and availability.
- Authentication, authorization, and accounting answer different questions and work together.
- A security control is useful when it is configured, checked, and supported by a recovery plan.
