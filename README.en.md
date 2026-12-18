<div align="center">

<h1>Abdelkarim Bourchkak</h1>

<p><strong>Application for an apprenticeship as IT specialist for system integration</strong></p>

<p>Networks · Windows &amp; Linux · Docker &amp; Monitoring</p>

<p><a href="README.md">Deutsche Fassung</a></p>

[![Docs check](https://github.com/karim-bourchkak/karim-bourchkak/actions/workflows/docs-check.yml/badge.svg)](https://github.com/karim-bourchkak/karim-bourchkak/actions/workflows/docs-check.yml)

</div>

## About me

I work through IT topics in a structured way and rebuild them in a lab:
networks with Cisco Packet Tracer, Windows Server and Linux administration,
and containers and monitoring with Docker, Prometheus and Grafana. I document
in German and verify results with reproducible tests.

What matters to me is showing the actual state: what works, what has been
tested — and where the limits are.

## Technologies

**Network**  
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![VLAN · ACL · IPsec](https://img.shields.io/badge/VLAN%20%C2%B7%20ACL%20%C2%B7%20IPsec-4B5563?style=flat-square)

**Systems**  
![Windows Server 2022](https://img.shields.io/badge/Windows%20Server%202022-0078D4?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Ubuntu Linux](https://img.shields.io/badge/Ubuntu%20Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white)

**Containers**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Monitoring & Code**  
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Selected projects

Six projects, documented from planning through implementation to verification.
The repositories contain configurations, screenshots and test results.

| Project | Focus | Evidence |
|---|---|---|
| **[Site-to-Site IPsec VPN](https://github.com/karim-bourchkak/Site-to-Site-IPsec-VPN)** | Cisco Packet Tracer, IKEv1/ESP, crypto maps | Bidirectional tunnel, tests T1–T7 passed |
| **[Enterprise LAN Segmentation with ACLs](https://github.com/karim-bourchkak/Enterprise-LAN-Segmentation-ACL-Security)** | VLANs, 802.1Q, router-on-a-stick, extended ACLs | Segmentation implemented, ACL gap fixed and verified, T1–T6 |
| **[Windows Server 2022 Domain Controller](https://github.com/karim-bourchkak/Windows-Server-2022-Domain-Controller)** | Active Directory, DNS, OUs/GPOs/backup | Screenshots T1-T11, logs T12-T15 (on the VM); OUs/GPOs/FGPP and system-state backup verified, gpresult text report (HTML export pending), CI green |
| **[Linux Server Hardening and Security](https://github.com/karim-bourchkak/Linux-Server-Hardening-and-Security)** | Ubuntu, SSH keys, UFW, Fail2ban, auditd, AIDE, TOTP | T1–T25; auditd/AIDE/TOTP verified on a real VM (15 OK / 1 WARN / 0 FAIL), CI green |
| **[Network Vulnerability Assessment and SSH Migration](https://github.com/karim-bourchkak/Network-Vulnerability-Assessment-SSH-Migration)** | Cisco IOS, Telnet risk, SSHv2 | Telnet blocked, SSHv2 active, 11 tests |
| **[Docker Monitoring Stack](https://github.com/karim-bourchkak/Docker-Monitoring-Stack)** | Docker Compose, Prometheus, Grafana, Alertmanager, nginx, MySQL | 9 containers, 17 tests, 4/4 goals, TLS + basic auth, alert webhook, digest pinning + Trivy, CI |

## How I work

- **Documentation in German** — understandable for readers, not just for me.
- **Tests instead of claims** — key statements are backed by output or
  screenshots.
- **Name the limits** — known gaps are documented in the repository instead of
  being hidden.
- **Reproducible** — Compose files, scripts and provisioning instead of manual
  clicks.
- **Automated checks** — GitHub Actions validates tests, Compose and syntax
  errors, image builds, local documentation links and the availability of the
  project repositories linked here.

## Current focus

I am deepening Docker and monitoring (Alertmanager, TLS, integration tests) and
continuing with Linux hardening and Cisco networks. Next steps are real
notification channels, managed certificates and more automation.

## Contact

The best way to reach me is GitHub:
[github.com/karim-bourchkak](https://github.com/karim-bourchkak)

Email: [bourchkakk@gmail.com](mailto:bourchkakk@gmail.com)

---

<sub>Status: December 2026 · All project statements can be verified in the
linked repositories.</sub>
