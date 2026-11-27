# 🛡️ Incident Response & Defensive Architecture: Bazaarjo Breach Case Study

**Analyst:** Rawan Semrin  
**Program:** NCSC — Masar Cybersecurity Training (Incident Handling & Response)  
**Frameworks Applied:** `NIST CSF 2.0` | `NIST SP 800-61r3` | `MITRE ATT&CK` | `MITRE D3FEND`  
**Classification:** `TLP:WHITE` — Educational & Portfolio Case Study  

---

## 1. Incident Scenario Overview

This case study analyzes a multi-stage enterprise intrusion targeting **Bazaarjo**, triggered by an infostealer infection (**Lumma Stealer**) that escalated into a cloud and source-code compromise:

> **Attack Chain:** `Phishing` ➔ `Credential & Cookie Theft (Lumma)` ➔ `SCM Compromise` ➔ `CI/CD Pipeline Abuse` ➔ `Cloud Environment Pivot` ➔ `Data Exfiltration`

---

## 2. Breach-to-IR Lifecycle Mapping (`NIST CSF 2.0 / SP 800-61r3`)

Mapping each stage of the intrusion to the six modern Incident Response lifecycle functions demonstrates the governance, technical controls, and operational actions required to prevent, detect, and contain the breach:

| IR Phase | Attack Stage Addressed | Recommended Control & Operational Strategy for Bazaarjo |
| :--- | :--- | :--- |
| **Govern** | Pre-Breach / Pipeline Governance | Establish strict organizational policies governing CI/CD pipeline access and maintain a dedicated Incident Response Plan addressing Source Control Management (SCM) compromises. |
| **Identify** | Asset & Blast Radius Mapping | Maintain an up-to-date inventory of critical assets—including SCM tokens, service accounts, and cloud repositories—to assess the potential blast radius of credential theft. |
| **Protect** | Phishing & Credential Theft | Enforce phishing-resistant Hardware Security Keys (`FIDO2/WebAuthn`) for SCM and cloud access to neutralize infostealer credential dumping, alongside Least Privilege in CI/CD pipelines. |
| **Detect** | Execution, Cloud Pivot & Exfiltration | Deploy Endpoint Detection and Response (EDR) to flag Lumma process injection behaviors and monitor cloud audit logs for anomalous API calls or bulk data transfers. |
| **Respond** | SCM & CI/CD Containment | Automatically revoke compromised sessions/tokens and isolate affected CI/CD runners upon detecting unauthorized SCM access to halt downstream exfiltration. |
| **Recover** | Cloud & Codebase Integrity | Restore cloud configurations from verified, immutable backups and conduct a full repository audit to ensure no malicious backdoors or persistence hooks remain in the codebase. |

---

## 3. MITRE ATT&CK to MITRE D3FEND Countermeasure Mapping

To translate threat intelligence into actionable defensive engineering, three core **Lumma Stealer** techniques are mapped directly to **MITRE D3FEND** countermeasures:

| MITRE ATT&CK Technique | MITRE D3FEND Countermeasure | Realistic Engineering Application at Bazaarjo |
| :--- | :--- | :--- |
| **`T1566`** — Phishing | **`D3-UT`** — User Training | Conduct recurring phishing simulations focused on modern infostealer delivery lures (e.g., ClickFix fake CAPTCHAs and trojanized software updates). |
| **`T1555`** — Credentials from Web Browsers | **`D3-CE`** — Credential Encryption | Disable native browser password caching via Group Policy and enforce enterprise password managers with OS-level credential protection to block browser vault dumping. |
| **`T1071`** — Application Layer Protocol (C2) | **`D3-ITF`** / **`D3-DNSF`** — Network & DNS Traffic Filtering | Enforce strict egress firewall rules and DNS sinkholing/filtering to block outbound HTTP POST communication to known Lumma C2 domains and high-risk TLDs. |

---

## 4. Architectural Reflection: Highest-Impact Control

**Which single defense would have helped Bazaarjo the most, and why?**

Implementing **Hardware Security Keys (`FIDO2/WebAuthn`)** during the **Protect** phase would have delivered the highest defensive return on investment. The entire intrusion hinged on initial credential and session theft via the Lumma infostealer. Because FIDO2 binds authentication cryptographically to both the hardware token and the legitimate domain origin, it prevents credential replay, phishing-induced token theft, and session hijacking—breaking the kill chain at its earliest pivot point far more reliably than user awareness training or post-compromise detection alone.
