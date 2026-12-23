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
      <h3>Real-Time Network Intrusion Detection (PFA)</h3>
      <p>Isolated VMware security lab connecting Kali Linux, a target server, and a <strong>Snort 2.9 IDS</strong> sensor with custom detection rules. Simulated 4 attack scenarios (<strong>SSH, directory traversal, Nmap NSE, SMB</strong>), inspected traffic in <strong>Wireshark</strong>, and evaluated false positives / false negatives.</p>
      <p><code>Snort 2.9</code> · <code>Wireshark</code> · <code>Kali Linux</code> · <code>Nmap NSE</code> · <code>VMware</code></p>
      <p><a href="https://salaheddinehaidarah.github.io/#snort-lab"><strong>Read Case Study →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>AWS Cloud Hosting &amp; Systems Infrastructure</h3>
      <p>Two practical placements at <strong>AUDIO GAMA (2023 &amp; 2024)</strong>: deployed and hosted an Ubuntu web server on <strong>AWS</strong> with domain and SSH/WinSCP administration, followed by <strong>Cisco</strong> routing, <strong>Ubuntu / Red Hat / Windows Server 2019</strong> admin, fiber performance testing, and <strong>Kali Linux</strong> vulnerability analysis.</p>
      <p><code>AWS</code> · <code>Ubuntu</code> · <code>Red Hat</code> · <code>Cisco</code> · <code>Kali Linux</code></p>
      <p><a href="https://salaheddinehaidarah.github.io/#aws-hosting"><strong>Read Case Study →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>MLOps Prediction API</h3>
      <p>End-to-end Python workflow linking a <strong>scikit-learn</strong> classifier to a <strong>FastAPI</strong> serving layer with Pydantic validation, <strong>MLflow</strong> artifact tracking, <strong>Docker</strong> containerization, pytest suite, and <strong>GitHub Actions</strong> CI checks.</p>
      <p><code>Python</code> · <code>FastAPI</code> · <code>MLflow</code> · <code>Docker</code> · <code>GitHub Actions</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/mlops-projet"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#mlops"><strong>Case Study →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Distributed Room Reservation &amp; Full-Stack Web</h3>
      <p>Multi-protocol <strong>Java 11</strong> distributed system combining <strong>REST (Jersey)</strong>, <strong>SOAP (JAX-WS)</strong>, <strong>RMI</strong>, <strong>TCP notifications</strong>, Swing UI, and MySQL — alongside a production <strong>Laravel &amp; MySQL</strong> e-commerce bookstore delivered at <strong>Chamila (2025)</strong>.</p>
      <p><code>Java 11</code> · <code>REST / SOAP / RMI</code> · <code>Laravel</code> · <code>MySQL</code></p>
      <p><a href="https://github.com/SalaheddineHaidarah/reservation-salles-distribue-main"><strong>Repository →</strong></a> &nbsp;·&nbsp; <a href="https://salaheddinehaidarah.github.io/#distributed-booking"><strong>Case Study →</strong></a></p>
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
