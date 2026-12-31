# Metasploitable 2 Security Assessment — EWB Cybersecurity Mini Project

[![Batch](https://img.shields.io/badge/Program-EWB%20Courses%20Batch%204-blue)](#project-overview)
[![Target](https://img.shields.io/badge/Target-Metasploitable%202-critical)](#project-overview)
[![Status](https://img.shields.io/badge/Scope-Isolated%20Lab%20Only-success)](#scope--compliance)

**Student:** Rajapandi D  
**Batch:** AI-Powered Cybersecurity Internship — Batch 4  
**Trainer:** Bhanu Prakash (EWB Courses)  
**Submission Date:** December 31, 2026  
**Final Report:** [Rajapandi_D_Security_Assessment_Report.pdf](miniproject/Rajapandi_D_Security_Assessment_Report.pdf)

---

## Project Overview

Controlled security assessment of an isolated **Metasploitable 2** virtual machine (`192.168.56.102`) from **Parrot OS** (`192.168.56.101/24` on `enp0s3`) over a VirtualBox Host-only network (`192.168.56.0/24`). Covers passive reconnaissance, host discovery, full-port/service enumeration, NSE false-negative analysis, and prioritized remediation.

## Key Highlights

- **Attack Surface:** 23 open TCP ports in `quick.txt` and 31 in `allports.txt` (legacy 2007–2010 services).
- **Critical Exposure:** Backdoored FTP (`vsftpd 2.3.4`, CVE-2011-2523) and exposed shell/backdoor listeners (`1524/tcp`), plus UnrealIRCd (`6667/tcp`) and outdated Apache/PHP/Samba stacks.
- **False Negatives:** Automated NSE checks missed key flaws in `ftp_vuln.txt` and `smb_vuln.txt`, reinforcing manual banner/NVD verification.

## Screenshots & Evidence Links

| Screenshot | Direct Link | Phase / Verification |
| :--- | :--- | :--- |
| ![S1 - Lab Network Interfaces](miniproject/S1.png) | [S1.png](miniproject/S1.png) | Host-only & NAT interface check on Parrot OS |
| ![S2 - Certificate Transparency](miniproject/S2.png) | [S2.png](miniproject/S2.png) | Passive subdomain lookup via `crt.sh` |
| ![S3 - Host Discovery](miniproject/S3.png) | [S3.png](miniproject/S3.png) | Lab host discovery and target confirmation |
| ![S4 - Service & Version Scan](miniproject/S4.png) | [S4.png](miniproject/S4.png) | Nmap service/version scan (`192.168.56.102`) |
| ![S5 - Compliance Appendix](miniproject/S5.png) | [S5.png](miniproject/S5.png) | Isolated out-of-scope verification (`vsftpd_234_backdoor`) |
| ![S6 - Web Diagnostics](miniproject/S6.png) | [S6.png](miniproject/S6.png) | HTTP/web exposure (`whatweb.txt`, `nikto.txt`) |

## Evidence & Scan Logs

- **Report:** [Rajapandi_D_Security_Assessment_Report.pdf](miniproject/Rajapandi_D_Security_Assessment_Report.pdf)
- **Recon & Discovery:** [hosts.txt](miniproject/hosts.txt), [whois.txt](miniproject/whois.txt), [dns_records.txt](miniproject/dns_records.txt)
- **Port & Service Scans:** [quick.txt](miniproject/quick.txt), [allports.txt](miniproject/allports.txt), [ver.txt](miniproject/ver.txt), [scripts.txt](miniproject/scripts.txt)
- **Vulnerability & Web:** [ftp_anon.txt](miniproject/ftp_anon.txt), [ftp_vuln.txt](miniproject/ftp_vuln.txt), [smb_os.txt](miniproject/smb_os.txt), [smb_vuln.txt](miniproject/smb_vuln.txt), [whatweb.txt](miniproject/whatweb.txt), [nikto.txt](miniproject/nikto.txt)

## Scope & Compliance

- Active testing stayed inside `192.168.56.0/24`; external `nmap.org` checks were passive public-record lookups (aligned with Sections 43 and 66 of the IT Act, 2000).
- The Dec 30 `hosts.txt` capture vs. Dec 31 `192.168.56.102` verification is documented in the report.
- `S5.png` is isolated as an out-of-scope compliance appendix—confirm with the trainer prior to grading.
