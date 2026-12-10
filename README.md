# Vo Quoc Huy - SOC Analyst Portfolio

Information Security student at the Posts and Telecommunications Institute of Technology (PTIT), aspiring SOC Analyst.

**Website:** https://h1yv0.github.io

## Projects by SOC function

| Domain | Project | Repository |
|---|---|---|
| Endpoint detection engineering | Insider Threat Detection (Sysmon, Elastic SIEM, EQL kill-chain correlation) | [Insider-PowerShell-Detection](https://github.com/h1yv0/Insider-PowerShell-Detection) |
| Endpoint detection engineering | Sideload Sentinel: DLL sideloading T1129, false-negative analysis, SOAR | [sideload-sentinel](https://github.com/h1yv0/sideload-sentinel) |
| Network detection (NIDS) | Suricata IDS/IPS for SMB networks: East-West T1046, threshold tuning, safe rule updates | [smb-ids-ips-optimization](https://github.com/h1yv0/smb-ids-ips-optimization) |
| Security operations tooling | Internal pentest engagement management system | [He-Thong-Kiem-Thu-Xam-Nhap-Noi-Bo](https://github.com/h1yv0/He-Thong-Kiem-Thu-Xam-Nhap-Noi-Bo) |
| Supporting labs | QRadar SSH brute-force lab, Security+ labs, OS security labs | [QRadar_SIEM](https://github.com/h1yv0/QRadar_SIEM), [Cybersecurity-_SY0701](https://github.com/h1yv0/Cybersecurity-_SY0701), [OS_Security](https://github.com/h1yv0/OS_Security) |

## Training
Cisco Security Operations Center (2025), Coursera Foundations of Cybersecurity (2025), CompTIA Security+ program at Academy IPMAC (2026).

## Contact
huyvo9864@gmail.com

---

## Maintaining the site

- Project pages: `_portfolio/*.md`. Each page sets `domain` (`endpoint`, `network` or `tooling`), which decides its section on the Projects page, plus `facts` and `links` for the fact box at the top.
- ATT&CK coverage: edit `_data/coverage.yml` only. The coverage page and the per-project tables are generated from it.
- Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (Jekyll, GitHub Pages). Pushing to `master` deploys through `.github/workflows/jekyll.yml`.
