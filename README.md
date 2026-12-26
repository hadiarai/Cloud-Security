# Cloud and Application Security — Lab Submissions (Labs 1–12)

Complete solved lab submissions for the **Cloud and Application Security** course
(Riphah International University), executed on a VMware lab setup with Kali Linux
(attacker/primary) and Ubuntu Server (target/backup) on a NAT network.
Every report contains real screenshots, measured results, and honest notes where
a test could not be performed — no invented output.

| Lab | Topic | Folder |
|-----|-------|--------|
| 1 | Secure Virtual Lab Environment | [lab-01-secure-virtual-lab](lab-01-secure-virtual-lab/) |
| 2 | Linux Server Hardening | [lab-02-linux-hardening](lab-02-linux-hardening/) |
| 3 | Network Security & Firewall | [lab-03-network-firewall](lab-03-network-firewall/) |
| 4 | Identity & Access Management, MFA | [lab-04-iam-mfa](lab-04-iam-mfa/) |
| 5 | Data Security & Encryption | [lab-05-data-security-encryption](lab-05-data-security-encryption/) |
| 6 | Data Loss Prevention (DLP) | [lab-06-dlp](lab-06-dlp/) |
| 7 | Web Application Security (OWASP Juice Shop) | [lab-07-web-application-security](lab-07-web-application-security/) |
| 8 | API Security (crAPI) | [lab-08-api-security](lab-08-api-security/) |
| 9 | Application Security (SecureInventory / CloudVault) | [lab-09-application-security](lab-09-application-security/) |
| 10 | Container & Cloud Application Security (SecureDocs / CloudCart) | [lab-10-container-cloud-security](lab-10-container-cloud-security/) |
| 11 | SOC, Logging & Incident Response (SecureCloud / EduShield) | [lab-11-soc-logging-incident-response](lab-11-soc-logging-incident-response/) |
| 12 | Cloud Backup, Disaster Recovery & Forensics (CloudResilience / MediCloud) | [lab-12-backup-dr-forensics](lab-12-backup-dr-forensics/) |

## How to read
- Each lab folder has the submission in **PDF** (preview directly on GitHub)
  and **Word (.docx)** (editable original).
- Lab 11 also includes the two evidence ZIPs (logs, rules, hash manifests).
- Screenshots showing secrets (passwords, MFA seeds, private keys) were excluded
  from the reports during writing; no credentials are stored in this repository.

## Lab environment
- VMware Workstation, NAT network 192.168.153.0/24
- Kali Linux — attacker / primary system
- Ubuntu Server — target / backup system
- Tools include: UFW, Fail2ban, OpenSSH, GnuPG, OpenSSL, OWASP ZAP, Burp Suite,
  Docker, Trivy, Semgrep, Bandit, pip-audit, restic, Sleuth Kit, SQLite
