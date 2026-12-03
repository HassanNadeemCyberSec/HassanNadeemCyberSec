# Hi, I'm Hassan 👋
**SOC Analyst moving into Identity & Access Management (IAM)** | Microsoft Entra ID · PowerShell · Microsoft Graph | Berlin, Germany

I'm a security analyst with 2.5 years of security experience, including nearly 2 years in a SOC
monitoring critical infrastructure (energy sector) across SIEM, firewall, NDR, EDR and
vulnerability management platforms. In the SOC I saw how many incidents start with an identity:
a stolen password, an over-privileged account, a forgotten app secret. That is why I am now
building hands-on IAM projects in my own Microsoft Entra ID tenant.

MSc in Cyber Security (thesis: security of CI/CD DevSecOps pipelines) · ISC2 CC

### 🔐 IAM portfolio
Five projects in my Entra ID lab tenant for a fictional German energy company, *NordGrid GmbH*.
Each one is written in PowerShell with Microsoft Graph, tested with Pester in GitHub Actions,
and documented with the business reason behind every control.

| # | Project | What it does |
|---|---|---|
| 1 | [**Identity lifecycle automation**](https://github.com/HassanNadeemCyberSec/entra-id-jml-automation) | Joiner-mover-leaver automation from an HR export: role-based groups, session revocation for leavers, orphan-account detection, audit log. Run live in the tenant. |
| 2 | [**Conditional Access framework**](https://github.com/HassanNadeemCyberSec/entra-id-conditional-access-framework) | Six Conditional Access policies as code (MFA, legacy auth, location, device), each with a business justification, a break-glass exclusion and a deploy script that refuses unsafe policies. 72 tests. |
| 3 | [**Access review (recertification)**](https://github.com/HassanNadeemCyberSec/entra-id-access-review) | Compares every account's groups, admin roles and MFA with HR data (15 rules: leavers, orphans, access drift, segregation of duties, admins without MFA), sends each manager a review file, removes what they reject with safety guards, and produces before/after audit evidence. Run live; removed a leftover Global Administrator and access drift. 62 tests. |
| 4 | [**Non-human identity inventory**](https://github.com/HassanNadeemCyberSec/entra-id-nonhuman-identity-inventory) | Finds every app registration and service principal and scores it against 14 risk rules (admin roles, dangerous permissions, long-lived secrets, missing owners). Run live; found a real leftover admin consent. 47 tests. |
| 5 | [**AD vs Entra ID vs Okta**](https://github.com/HassanNadeemCyberSec/iam-platform-comparison) | Written comparison of user creation, MFA and the joiner-mover-leaver lifecycle on the three platforms, with one HR-driven engine that generates the exact AD cmdlets, Graph and Okta API calls for each. 40 tests. |

People → how people sign in → who still needs which access → the identities that are not people → how the platforms compare.

### 🔍 Areas of expertise
- **Identity & Access Management** — Entra ID user lifecycle (JML), role-based access, Conditional Access, app registrations and service principals, access reviews and segregation of duties, least privilege
- **Security Monitoring & Alert Triage** — SOC operations, SIEM log analysis, false-positive tuning
- **Incident Response** — investigation, containment, escalation and incident reporting
- **Threat Detection** — IOC enrichment, lateral movement and C2 detection, MITRE ATT&CK
- **Vulnerability Management** — risk-based prioritisation and remediation tracking (Tenable SC)
- **Automation & DevSecOps** — PowerShell, Microsoft Graph, Pester, GitHub Actions, SAST and secret scanning

### 🛠️ Tools & technologies
| Category | Tools |
|---|---|
| Identity | Microsoft Entra ID, Microsoft Graph, Conditional Access |
| Automation | PowerShell, Pester, GitHub Actions, Git |
| SIEM / Log Analysis | FortiAnalyzer, Splunk fundamentals |
| Network Detection (NDR / IDS) | Vectra NDR, FireEye NX |
| Endpoint / Email (EDR, XDR) | Trend Micro full suite (antivirus, EDR, XDR, email security) |
| Vulnerability Management | Tenable SC |
| Platforms | Linux CLI, Kali Linux, VMware |
| Frameworks | MITRE ATT&CK, NIST CSF, ISO 27001 |

### 🎓 Other projects
- [devsecops-thesis-pipeline](https://github.com/HassanNadeemCyberSec/devsecops-thesis-pipeline) — MSc thesis: GitHub Actions pipeline with CodeQL, OWASP ZAP and Trivy against OWASP Juice Shop

### 📜 Certifications
- ISC2 Certified in Cybersecurity (CC)
- CompTIA Security+ (SY0-701) — in progress

### 📫 Connect
[LinkedIn](https://www.linkedin.com/in/hassan-nadeem-0b7729253) · open to IAM and SOC roles in Germany
