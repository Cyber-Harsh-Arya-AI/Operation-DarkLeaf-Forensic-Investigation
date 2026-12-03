# Operation DarkLeaf — Digital Forensics Case Study

A public, sanitized showcase of an educational cybersecurity capstone investigation by **Harsh Arya**.

## Live demo

**Vercel:** https://operation-darkleaf-animeharsh992-6699.vercel.app/

## Investigation overview

This project presents an evidence-led review of a simulated intrusion at BrightLeaf Organics. The investigation is organised around five workstreams:

1. **Network forensics** — packet-capture analysis, service discovery, plaintext protocol exposure, and periodic HTTP beacon assessment.
2. **Log analysis** — SSH authentication patterns, account access, privileged command activity, and persistence indicators.
3. **Disk forensics** — image integrity verification, FAT12 filesystem examination, and deleted-artifact recovery.
4. **Attack reconstruction** — cross-source incident timeline and MITRE ATT&CK technique mapping.
5. **Reporting and response** — risk prioritisation, defensive controls, and incident-response recommendations.

## Tools and techniques

- Kali Linux, TShark, Wireshark
- TCP stream reconstruction and protocol filtering
- Linux authentication-log review
- FAT12 filesystem examination and deleted-file recovery
- SHA-256 integrity verification
- MITRE ATT&CK mapping and evidence correlation

## Key analytical conclusions

- FTP control traffic exposed credentials in cleartext.
- SSH authentication logs showed a failure pattern consistent with password spraying, followed by successful access.
- Subsequent log events documented privileged activity and a root cron execution command.
- A recovered deleted artifact contained references consistent with data staging.
- The evidence supports a coherent intrusion hypothesis, but does **not** independently establish successful data exfiltration or real-world actor attribution.

## Public evidence handling

This repository intentionally contains only a sanitized portfolio summary and static showcase. It does **not** contain original PCAPs, disk images, authentication logs, captured credentials, tokens, keys, encoded beacon values, operational indicators, sensitive challenge flags, or the detailed internship report containing sensitive evidence.

The detailed report and original challenge evidence should be shared only through the internship's approved submission channel.

## Run locally

No build step or package installation is required:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Scope and limitations

All analysis is based on supplied educational artifacts in an authorised lab environment. A recovered artifact describing staged files is evidence of staging references or intent, not proof that transfer or exfiltration completed. PCAP-relative timing and authentication-log wall-clock time are not assumed to share a synchronised clock. Attribution is not asserted.

## Author

**Harsh Arya**  
B.Tech — Computer Science & Engineering (IoT, Cybersecurity and Blockchain)  
Cybersecurity & Ethical Hacking