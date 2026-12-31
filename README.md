# EWB Cybersecurity Mini Project — Metasploitable 2 Security Assessment

**Student:** Rajapandi D (Batch 4)  
**Trainer:** Bhanu Prakash (EWB Courses)  
**Submission Date:** December 31, 2026  
**Environment:** Parrot OS (`192.168.56.101/24` on `enp0s3`) → Metasploitable 2 (`192.168.56.102`, VirtualBox Host-only)

## Overview
Passive reconnaissance, host discovery, service enumeration, script-based vulnerability analysis, and risk rating for an isolated Metasploitable 2 lab target, including documentation of NSE false negatives (`ftp_vuln.txt`, `smb_vuln.txt`) and remediation priorities.

## Report & Evidence Files
- **Report:** [EWB Cybersecurity Mini Project Report .pdf](miniproject/EWB%20Cybersecurity%20Mini%20Project%20Report%20.pdf)
- **Screenshots (`miniproject/`):** `S1.png`–`S6.png`
- **Recon & Discovery Logs:** `whois.txt`, `dns_records.txt`, `hosts.txt`
- **Port & Service Scans:** `quick.txt`, `allports.txt`, `ver.txt`, `scripts.txt`
- **Vulnerability & Web Logs:** `ftp_anon.txt`, `ftp_vuln.txt`, `smb_os.txt`, `smb_vuln.txt`, `whatweb.txt`, `nikto.txt`

## Scope & Compliance Notes
- Testing was restricted to the isolated VirtualBox Host-only network (`192.168.56.0/24`) and passive public-record lookups for `nmap.org` (aligned with legal boundaries under Sections 43 and 66 of the IT Act, 2000).
- The earlier `hosts.txt` capture (Dec 30) differed from the Dec 31 verification (`192.168.56.102`), which is documented in the report.
- `S5.png` (`unix/ftp/vsftpd_234_backdoor` verification) is isolated as an out-of-scope compliance reference and should be confirmed with the trainer prior to grading.
