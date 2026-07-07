# Home SOC Lab — Wazuh Endpoint Monitoring & Hardening

A self-directed project to gain hands-on SIEM/endpoint security tooling experience by deploying Wazuh (open-source SIEM/XDR) against a real Windows 11 endpoint, then using it to drive two concrete security improvements: CIS benchmark hardening and critical vulnerability remediation.

Built as part of ongoing GRC/Blue Team portfolio development while completing a Master of Cybersecurity (Cyber Defence) at the University of Queensland.

## Why this project

Most entry-level cybersecurity coursework covers theory and simulated exercises. This project was built to close a specific gap: hands-on experience with a real SIEM/XDR platform, applied to a real (not simulated) endpoint, with measurable before/after results.

## Environment

| Component | Detail |
|---|---|
| Wazuh manager | v4.14.6, deployed via official OVA in VirtualBox |
| Manager OS | Amazon Linux 2023 (pre-packaged) |
| Monitored endpoint | Windows 11 Home, physical laptop (Lenovo Legion 5) |
| Network | Host-only/NAT virtual network between VM and host |

## What was done

### 1. Deployment
- Imported the official Wazuh OVA into VirtualBox and configured networking so the manager could communicate with the host machine
- Deployed the Wazuh agent onto a real Windows 11 endpoint (not a VM) via the dashboard's guided agent installer
- Verified agent connectivity — confirmed "Active" status in the Wazuh dashboard

![Agent connected](screenshots/01-agent-connected.webp)

### 2. CIS Benchmark hardening (Configuration Assessment)
Used Wazuh's built-in Security Configuration Assessment (SCA) module to run the **CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0** (482 individual checks) against the endpoint.

**Baseline:**

![CIS baseline](screenshots/02-cis-baseline-27pct.webp)

- 128/482 passed (27%)

**Remediation approach:**
Rather than chasing 100% compliance (unrealistic and inappropriate for a personal, non-domain-joined device), each failed control was individually triaged into one of three categories:

| Category | Action |
|---|---|
| ✅ Safe to fix | Applied via native Windows commands (`net accounts`, targeted registry edits) |
| ⚠️ Judgment call | Evaluated trade-offs (e.g., renaming default accounts) before applying |
| ❌ Not applicable | Documented as an accepted risk/exception with rationale (see below) |

**Fixes applied:**
- Enforced password history (24 passwords)
- Minimum password length (14 characters) + removed the legacy 14-character enforcement ceiling via registry
- Minimum password age (1+ day)
- Account lockout duration, threshold, and reset counter window
- Forced audit policy subcategory settings
- Renamed default local Administrator account
- Disabled storage of network credentials

**Documented exceptions (not fixed, with reasoning):**
- *"Shut down system if unable to log security audits"* — rejected: real risk of forced shutdown/data loss with no enterprise log management behind a personal device
- *Domain member: secure channel encryption controls* — not applicable: device is workgroup, not domain-joined
- *"Block Microsoft accounts"* — not applicable: device authenticates via Microsoft account by design; enforcing this would break intended sign-in

**After remediation:**

![CIS after](screenshots/03-cis-after-132passed.webp)

- 132/482 passed, up from 128 — with additional fixes applied afterward bringing the working score to **29%**

This mirrors a real GRC workflow: not every control applies to every environment, and defensible, documented risk acceptance is as important as the fixes themselves.

### 3. Critical vulnerability remediation
Used Wazuh's Vulnerability Detection module, which continuously checks installed software against known CVE databases.

**Baseline — 46 Critical severity vulnerabilities identified:**

![Vulnerability baseline](screenshots/05-vuln-baseline-46critical.webp)

- 45 CVEs in an outdated Google Chrome installation
- 1 CVE in Microsoft Visual Studio Code

**Remediation step 1 — updated Chrome to the latest version:**

![After Chrome update](screenshots/06-vuln-after-chrome-1critical.webp)

- Critical count dropped from 46 → 1

**Remediation step 2 — updated VS Code to the latest version:**

![Final state](screenshots/07-vuln-final-0critical.webp)

- Critical count: **46 → 0**

## Key takeaways

- Deployed and configured a real SIEM/XDR platform (Wazuh) end-to-end: manager, agent, dashboard
- Ran and interpreted a CIS benchmark compliance scan, and understood *why* not every failed control should be "fixed" — some require documented risk acceptance instead
- Used a vulnerability detection module to identify and remediate real, unpatched CVEs on a live endpoint
- Practiced translating security findings into a clear before/after narrative — a core GRC and Blue Team communication skill

## Next steps

- Configure real-time File Integrity Monitoring on user directories
- Add a network-based detection layer (Security Onion) alongside the endpoint-focused Wazuh setup
- Simulate a MITRE ATT&CK technique (e.g., via Atomic Red Team) and document detection coverage

---

*This lab was built entirely on personal hardware for skill-building and portfolio purposes. Screenshots show a personal device; some identifying details are visible and this is a personal, non-production environment.*
