<div align="center">
  <a href="https://salaheddinehaidarah.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img src="./assets/hero-dark.svg" width="100%" alt="Salaheddine Haidarah (Haidarah Salaheddine) — Cybersecurity, Cloud Security & IAM Engineering Student at ISMAGI Rabat" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://salaheddinehaidarah.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-salaheddinehaidarah.github.io-0B110D?style=for-the-badge&logo=githubpages&logoColor=7EE7AA" alt="Salaheddine Haidarah Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/salaheddine-haidarah-887261223/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0B110D?style=for-the-badge&logo=linkedin&logoColor=7EE7AA" alt="Salaheddine Haidarah on LinkedIn" />
  </a>
  <a href="https://tryhackme.com/p/salaheddinehaidarah">
    <img src="https://img.shields.io/badge/TryHackMe-Labs-0B110D?style=for-the-badge&logo=tryhackme&logoColor=7EE7AA" alt="Salaheddine Haidarah on TryHackMe" />
  </a>
  <a href="mailto:salaheddinehaidarah1@gmail.com">
    <img src="https://img.shields.io/badge/Email-PFE_2027-0B110D?style=for-the-badge&logo=gmail&logoColor=7EE7AA" alt="Email Salaheddine Haidarah" />
  </a>
</p>

---

### `whoami` — Salaheddine Haidarah (`Haidarah Salaheddine`)

I am **Salaheddine Haidarah** (also indexed as **Haidarah Salaheddine**), a final-year **Cybersecurity & Cloud Computing Engineering student at ISMAGI (Rabat, Morocco)**, holding a **University License in Information Systems Engineering (ENSA Kénitra)** and a **Specialized Diploma in Digital Infrastructure & Cloud Computing (ISTA Maamora — 17.10/20)**.

My work connects **network intrusion detection (Snort 2.9 & Wireshark)**, **Linux & Windows infrastructure administration**, **cloud hosting on AWS**, and **backend/MLOps engineering** — building toward a career in **Cloud Security, Identity & Access Management (IAM), and DevSecOps**.

> **Availability:** Seeking a **6-month End-of-Studies Internship (PFE)** in **Cloud Security or IAM** starting **January or February 2027** (Rabat / Casablanca / Remote).

---

### Principal Identity Policy (`iam-principal-policy.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SalaheddineHaidarahIdentity",
      "Effect": "Allow",
      "Principal": {
        "Engineer": "arn:aws:iam::ma-rabat:user/SalaheddineHaidarah",
        "Alias": ["Salaheddine Haidarah", "Haidarah Salaheddine"]
      },
      "Action": [
        "netsec:DeploySnortIDSAndAnalyzeWiresharkPCAP",
        "cloud:HostAndHardenAWSUbuntuWorkloads",
        "iam:DesignLeastPrivilegeAccessControls",
        "sysadmin:ManageUbuntuRedHatWindowsServerCisco",
        "dev:BuildPythonFastAPIDockerJavaLaravelServices"
      ],
      "Resource": [
        "edu:ISMAGI-Rabat:Cybersecurity-Cloud-Engineering-2027",
        "edu:ENSA-Kenitra:LUS-Information-Systems-2024",
        "edu:ISTA-Maamora:Cloud-Computing-DTS-17.10-2023"
      ],
      "Condition": {
        "StringEquals": {
          "pfe:Duration": "6-Months",
          "pfe:StartWindow": "Jan-Feb-2027",
          "pfe:Focus": "CloudSecurity-IAM-DevSecOps"
        }
      }
    }
  ]
}
```

---

### Core Security & Cloud Pillars

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/domains-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/domains-light.svg" />
    <img src="./assets/domains-dark.svg" width="100%" alt="Core Security and Cloud Engineering Pillars of Salaheddine Haidarah" />
  </picture>
</div>

---

### Selected Security, Cloud & Engineering Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Centralized SIEM, Sysmon &amp; Snort IDS Lab</h3>
      <p>End-to-end blue-team collector routing <strong>rsyslog (UDP/TCP 514)</strong>, <strong>Windows Sysmon JSON</strong>, and <strong>6 custom Snort 2.9 IDS signatures</strong> (ICMP, SYN scan, SSH brute force, webshell <code>cmd=</code>, PowerShell <code>.ps1</code>, <code>sqlmap</code>) with noise throttling and UTC <code>jq</code> attack correlation.</p>
      <p><code>Snort 2.9</code> · <code>rsyslog</code> · <code>Sysmon</code> · <code>jq</code> · <code>PowerShell</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/siem-centralized-logging-snort-sysmon"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#siem-lab"><strong>Case Study →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Windows 10 DFIR &amp; Volatility 3 Memory Forensics</h3>
      <p>Standards-aligned (<strong>NIST SP 800-86 / ISO 27037 / RFC 3227</strong>) live RAM &amp; pagefile acquisition with <strong>FTK Imager</strong>, SHA-256 chain of custody, <strong>Atomic Red Team (MITRE ATT&amp;CK)</strong> emulation, and <strong>Volatility 3</strong> triage (<code>pslist</code>, <code>netscan</code>, CSV <code>malfind</code>).</p>
      <p><code>Volatility 3</code> · <code>FTK Imager</code> · <code>MITRE ATT&amp;CK</code> · <code>DFIR</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/windows-dfir-memory-forensics"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#dfir-ram"><strong>Case Study →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Black-Box Penetration Test — Stapler (CVSS v3.1)</h3>
      <p>Structured 4-phase black-box audit (recon, enum, manual validation, remediation) uncovering <strong>7 findings</strong> (2 High, 2 Medium, 2 Low, 1 Info) across Samba anonymous read/write shares, active FTP, MySQL exposure, and SMB signing, with objective verification commands.</p>
      <p><code>Nmap</code> · <code>enum4linux</code> · <code>smbclient</code> · <code>CVSS v3.1</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/blackbox-pentest-stapler"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#pentest-stapler"><strong>Case Study →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>IoT Smart Home &amp; Smart Clinic MQTT Lab</h3>
      <p>Cisco Packet Tracer topologies implementing <strong>WPA2-PSK/AES</strong> Wi-Fi, automated IoT safety/climate rules, authenticated <strong>MQTT Broker</strong> pub/sub &amp; <code>maison/#</code> wildcard telemetry, plus a production <strong>MQTTS/TLS 8883 + X.509 ACL</strong> hardening architecture.</p>
      <p><code>MQTT</code> · <code>WPA2-AES</code> · <code>Cisco Packet Tracer</code> · <code>TLS</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/iot-mqtt-smart-home-lab"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#iot-mqtt"><strong>Case Study →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>AWS Hosting, Snort PFA &amp; Systems Infrastructure</h3>
      <p>ISMAGI PFA <strong>Snort 2.9 + Wireshark</strong> real-time attack detection lab alongside two <strong>AUDIO GAMA (2023 &amp; 2024)</strong> placements covering <strong>AWS Ubuntu web hosting</strong>, Cisco routing, RHEL/Windows Server 2019 admin, and Kali Linux vulnerability audits.</p>
      <p><code>AWS</code> · <code>Snort</code> · <code>Wireshark</code> · <code>Cisco</code> · <code>Red Hat</code></p>
      <p><a href="https://salaheddinehaidarah.github.io/#snort-lab"><strong>Snort PFA →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#aws-hosting"><strong>AWS Case Study →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>MLOps Prediction API &amp; Distributed Java Booking</h3>
      <p>Containerized <strong>FastAPI + scikit-learn + MLflow + Docker + GitHub Actions</strong> serving pipeline alongside a multi-protocol <strong>Java 11</strong> distributed system (<strong>REST, SOAP, RMI, TCP</strong>, Swing, MySQL) and a Laravel e-commerce platform (Chamila 2025).</p>
      <p><code>Python</code> · <code>FastAPI</code> · <code>Docker</code> · <code>Java 11</code> · <code>Laravel</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/mlops-projet"><strong>MLOps Repo →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/SalaheddineHaidarah/reservation-salles-distribue-main"><strong>Java Repo →</strong></a></p>
    </td>
  </tr>
</table>

---

### Academic & Field Progression

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/timeline-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/timeline-light.svg" />
    <img src="./assets/timeline-dark.svg" width="100%" alt="Academic and Internship Progression Timeline of Salaheddine Haidarah (2021-2027)" />
  </picture>
</div>

---

### Technical Matrix

| Domain | Verified Stack & Tools |
| :--- | :--- |
| **Cybersecurity & Detection** | `Snort 2.9` · `Wireshark` · `Nmap` · `Kali Linux` · `Hydra` · `Intrusion Detection` · `Vulnerability Analysis` · `IAM Foundations` |
| **Cloud & Virtualization** | `AWS` · `Microsoft Azure` · `Google Cloud` · `OpenStack` · `CloudStack` · `VMware` · `VirtualBox` · `Docker` |
| **Systems & Networking** | `Linux (Ubuntu, Red Hat)` · `Windows Server 2019` · `Cisco Routing` · `SSH` · `WinSCP` · `TCP/IP` |
| **Programming & Scripting** | `Python` · `Bash` · `PowerShell` · `SQL` · `Java` · `C / C++` |
| **Web, APIs & Delivery** | `FastAPI` · `MLflow` · `Laravel` · `MySQL` · `Tailwind CSS` · `Alpine.js` · `GitHub Actions` |
| **Languages** | **Arabic** (Native) · **French** (Advanced) · **English** (Advanced) |

---

### Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SalaheddineHaidarah/SalaheddineHaidarah/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SalaheddineHaidarah/SalaheddineHaidarah/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/SalaheddineHaidarah/SalaheddineHaidarah/output/github-contribution-grid-snake-dark.svg" width="100%" alt="Salaheddine Haidarah GitHub contribution graph animation" />
  </picture>
</div>

---

<div align="center">
  <a href="https://salaheddinehaidarah.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
      <img src="./assets/footer-dark.svg" width="100%" alt="Salaheddine Haidarah (Haidarah Salaheddine) — Kénitra & Rabat, Morocco" />
    </picture>
  </a>
</div>
