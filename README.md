<!--
  Operation DarkLeaf
  Public portfolio README. Do not add credentials, raw evidence, or live operational indicators.
-->

<div align="center">

# 🌿 OPERATION DARKLEAF

### Digital Forensics · Incident Response · Cybersecurity Investigation

**An evidence-led reconstruction of a simulated intrusion at BrightLeaf Organics.**

<p>
  <a href="https://operation-darkleaf-animeharsh992-6699.vercel.app/"><strong>🌐 View Live Case Study</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/Cyber-Harsh-Arya-AI/Operation-DarkLeaf-Forensic-Investigation"><strong>💻 Explore Repository</strong></a>
</p>

![Project Status](https://img.shields.io/badge/status-completed-20c997?style=for-the-badge)
![Deployment](https://img.shields.io/badge/deployed-Vercel-black?style=for-the-badge&logo=vercel)
![Focus](https://img.shields.io/badge/focus-digital%20forensics-0ea5e9?style=for-the-badge)
![Scope](https://img.shields.io/badge/environment-authorised%20lab-64748b?style=for-the-badge)

</div>

---

## 📌 At a glance

Operation DarkLeaf is a cybersecurity capstone investigation built around a simulated compromise of **BrightLeaf Organics**. The work correlates three evidence sources—network traffic, authentication/system logs, and a disk image—to reconstruct suspicious activity, recover a deleted artifact, map observed behaviour to MITRE ATT&CK, and recommend practical defensive controls.

| Project detail | Description |
|---|---|
| **Author** | Harsh Arya |
| **Programme** | Tekloomy Cybersecurity & Ethical Hacking Internship |
| **Academic background** | B.Tech — Computer Science & Engineering (IoT, Cybersecurity & Blockchain) |
| **Investigation type** | Network, log and disk forensics |
| **Environment** | Supplied educational / authorised lab artifacts |
| **Public showcase** | [operation-darkleaf…vercel.app](https://operation-darkleaf-animeharsh992-6699.vercel.app/) |
| **Repository** | [Cyber-Harsh-Arya-AI/Operation-DarkLeaf-Forensic-Investigation](https://github.com/Cyber-Harsh-Arya-AI/Operation-DarkLeaf-Forensic-Investigation) |

> **Evidence boundary:** This repository and its live site are intentionally sanitised. They are a public project showcase, not a public release of the original forensic evidence or the restricted internship submission report.

---

## 🧭 Investigation objectives

The challenge was structured into five assessed workstreams:

| Phase | Workstream | Weight | Objective |
|:---:|---|:---:|---|
| 01 | **Network forensics** | 25 pts | Identify service discovery, inspect exposed protocols and credentials, and assess suspicious beacon-like traffic. |
| 02 | **Log analysis** | 20 pts | Correlate authentication failures, successful account access, privileged commands and persistence indicators. |
| 03 | **Disk forensics** | 20 pts | Verify image integrity, examine the FAT12 filesystem and recover a deleted artifact. |
| 04 | **Attack reconstruction** | 20 pts | Build a cross-source incident narrative and map supported behaviours to MITRE ATT&CK. |
| 05 | **Reporting & defence** | 15 pts | Communicate business impact, prioritise risks and recommend mitigations. |
| | **Total** | **100 pts** | |

### Investigation workflow

```mermaid
flowchart TD
    A["Evidence intake"] --> B["Network traffic analysis"]
    A --> C["Authentication & system log review"]
    A --> D["Disk image examination"]
    B --> E["Cross-source correlation"]
    C --> E
    D --> E
    E --> F["Incident timeline"]
    F --> G["MITRE ATT&CK mapping"]
    G --> H["Risk assessment"]
    H --> I["Recommendations & final report"]
```

---

## 🔎 Key findings

The following is a high-level summary of findings supported by the supplied challenge artifacts. Sensitive values and operational indicators are deliberately withheld.

### 1. Network forensics

- Identified TCP service-discovery activity against the lab host.
- Confirmed that FTP control traffic exposed a login exchange in **cleartext**.
- Reconstructed HTTP request/response conversations and identified repeated, beacon-like requests at a regular interval.
- Decoded a Base64 value carried in a custom HTTP header. The decoded value was assessed separately from the HTTP Host header; these two fields were not treated as interchangeable.
- Distinguished observed network activity from actions that the capture did not establish.

### 2. Log analysis

- Identified repeated SSH authentication failures across multiple account names, consistent with a **password-spraying pattern**.
- Observed a subsequent successful SSH authentication for the account under investigation.
- Correlated the successful access with privileged command activity, including a root-shell invocation.
- Identified root crontab modification and a later root cron command invoking a remote script.
- The log evidence records the command invocation; it does not preserve the remote script's contents or independently prove its full execution outcome.

### 3. Disk forensics

- Verified the supplied disk image against the challenge-provided SHA-256 reference.
- Identified the filesystem as **FAT12**.
- Recovered a deleted text artifact containing a staging list, an account reference and a persistence reference.
- Treated the recovered list as evidence of staging references / intent—not as independent proof that every listed file was successfully collected or exfiltrated.

### 4. Correlated assessment

Taken together, the packet capture, system logs and recovered artifact support a coherent simulated-intrusion hypothesis involving reconnaissance, exposed credentials, suspicious remote access, privileged activity and persistence-related behaviour.

**Important limitation:** The reviewed evidence did not independently establish successful data exfiltration. No FTP file-transfer command was identified in the reviewed evidence, and the recovered staging list alone does not prove that a transfer completed.

---

## 🧩 MITRE ATT&CK alignment

The table below maps techniques to behaviours visible in the supplied evidence. It is not an attribution statement, and a technique mapping does not imply that every downstream action succeeded.

| Tactic area | Technique | Evidence-led interpretation |
|---|---|---|
| Discovery | [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | TCP probing and service discovery observed in the packet capture. |
| Credential Access | [T1110.003 — Password Spraying](https://attack.mitre.org/techniques/T1110/003/) | Repeated SSH failures across multiple usernames were consistent with spraying. The attempted password value was not present in the log. |
| Initial Access / Persistence | [T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/) | A successful authentication was recorded for the account under investigation. |
| Lateral Movement / Remote Services | [T1021.004 — SSH](https://attack.mitre.org/techniques/T1021/004/) | SSH was the remote access service represented in the authentication evidence. |
| Privilege Escalation | [T1548.003 — Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) | A sudo event invoked a root shell. |
| Persistence | [T1053.003 — Cron](https://attack.mitre.org/techniques/T1053/003/) | Root crontab editing and a subsequent root cron command were recorded. |
| Command and Control | [T1071.001 — Web Protocols](https://attack.mitre.org/techniques/T1071/001/) | Repeated HTTP communication was present in the packet capture. |
| Command and Control / Transfer | [T1105 — Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) | A logged command attempted to retrieve a remote script. The script body and execution outcome were not preserved. |
| Execution | [T1059.004 — Unix Shell](https://attack.mitre.org/techniques/T1059/004/) | The recorded cron command piped a remote response into a shell. |
| Collection | [T1074.001 — Local Data Staging](https://attack.mitre.org/techniques/T1074/001/) | A recovered artifact referenced files as staged; completion of collection was not independently verified. |

**Not claimed as confirmed:** [T1041 — Exfiltration Over C2 Channel](https://attack.mitre.org/techniques/T1041/) is not presented as a confirmed technique because the reviewed artifacts did not independently prove successful exfiltration.

---

## 🛠️ Tools & techniques

### Forensic environment

| Tool | Use in the investigation |
|---|---|
| **Kali Linux** | Forensic analysis environment and command-line workflow. |
| **Wireshark** | Packet inspection, protocol dissection and stream analysis. |
| **TShark** | Display filtering, packet extraction and command-line PCAP analysis. |
| **Autopsy** | Filesystem examination and deleted-artifact recovery workflow. |
| **SHA-256 utilities** | Integrity verification of the supplied disk image. |
| **Linux command-line tools** | Log review, text processing and evidence correlation. |
| **MITRE ATT&CK** | Classification of observed adversary behaviours. |

### Core techniques applied

- Packet filtering and TCP stream reconstruction.
- FTP and HTTP protocol inspection.
- Base64 decoding and HTTP-header interpretation.
- Authentication-log pattern analysis.
- Privileged-command and cron-event correlation.
- Filesystem identification and deleted-file recovery.
- Hash verification and evidence-led timeline reconstruction.
- Separation of **direct observation**, **analytical inference** and **unverified hypothesis**.

---

## 🛡️ Risk assessment & defensive recommendations

| Priority | Risk | Recommended action |
|---|---|---|
| **Critical** | Password-only remote access can be compromised through guessing or exposed credentials. | Enforce strong MFA for remote and privileged access; migrate SSH access to validated key-based authentication and disable password authentication where operationally safe. |
| **Critical** | Credentials sent through plaintext FTP can be intercepted. | Replace FTP with SFTP or another appropriately secured transfer method; rotate exposed credentials and audit their reuse. |
| **High** | Repeated authentication attempts may go undetected. | Centralise authentication logs, alert on distributed username failures, rate-limit attempts and review account lockout policy. |
| **High** | Unauthorised scheduled tasks can provide persistence. | Monitor cron and other scheduled-task changes, alert on privileged modifications, and baseline approved jobs. |
| **High** | Privileged access may be broader than required. | Apply least privilege, review sudoers rules and use privileged access management where appropriate. |
| **High** | Incident evidence may be incomplete or altered. | Preserve logs centrally, maintain reliable time synchronisation, protect forensic evidence and test incident-response procedures. |

### Single most important control

**Enforce strong multi-factor authentication for all remote and privileged access.**

MFA reduces the likelihood that a guessed or exposed password alone is sufficient to access an account. It should be paired with credential rotation, least privilege, centralised monitoring and the removal of insecure legacy protocols.

---

## 🧪 Reproduce the public showcase locally

The portfolio site is intentionally lightweight: plain HTML and CSS, with no package installation, build process or application backend required.

### 1. Clone the repository

```bash
git clone https://github.com/Cyber-Harsh-Arya-AI/Operation-DarkLeaf-Forensic-Investigation.git
cd Operation-DarkLeaf-Forensic-Investigation
```

### 2. Start a local web server

```bash
python3 -m http.server 8000
```

### 3. Open the site

Visit [http://localhost:8000](http://localhost:8000).

---

## 🚀 Deployment

The static showcase is deployed on **Vercel** and linked to this GitHub repository.

- **Production site:** [Open Operation DarkLeaf](https://operation-darkleaf-animeharsh992-6699.vercel.app/)
- **Production branch:** `main`
- **Deployment model:** Git-linked deployment from the repository.
- **Updates:** Changes pushed to `main` can trigger a new Vercel deployment.

---

## 📁 Repository structure

```text
Operation-DarkLeaf-Forensic-Investigation/
├── index.html      # Responsive public case-study website
├── README.md       # Project overview and investigation summary
├── .gitignore      # Excludes raw evidence and sensitive files
└── .nojekyll       # Static-hosting marker
```

---

## 🔐 Responsible disclosure & evidence handling

This is an **educational project based on supplied challenge artifacts and an authorised lab environment**. It is not a report of a verified real-world breach, and it does not identify or attribute activity to a real-world threat actor.

To protect the integrity of the challenge evidence and avoid exposing sensitive material, this public repository intentionally excludes:

- Original packet captures, disk images and authentication/system logs.
- Captured credentials, passwords, private keys, tokens and environment secrets.
- Exact operational indicators, decoded beacon values, internal lab details and challenge flags.
- The detailed internship submission report where it contains sensitive evidence.

The original evidence and detailed report should be submitted only through the internship provider's approved channel. Do not upload them to this public repository.

### Analytical limitations

- A command recorded in a log is evidence that the command was invoked, not by itself proof that the remote content executed successfully.
- A recovered staging list is not proof that all referenced files were acquired or exfiltrated.
- The available packet-capture relative times and log wall-clock times were not assumed to be synchronised.
- No real-world actor attribution is made.
- Findings are limited to the supplied artifacts and the scope of the exercise.

---

## 👤 Author

<div align="left">

**Harsh Arya**  
B.Tech — Computer Science & Engineering  
Specialisation: IoT, Cybersecurity & Blockchain  
Focus areas: Digital Forensics · Incident Response · Network Security · Blue Team Operations

[![GitHub](https://img.shields.io/badge/GitHub-Cyber--Harsh--Arya--AI-181717?style=flat&logo=github)](https://github.com/Cyber-Harsh-Arya-AI)

</div>

---

<div align="center">

**Operation DarkLeaf**  
*Investigate carefully. Correlate evidence. Report what the artifacts actually prove.*

</div>
