<div align="center">

<img src="./assets/profile-banner.svg" alt="Yusuf M. — DevOps, Cloud Security and DevSecOps" width="100%"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's_connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yusuf-m-tech/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Explore_my_work-253B54?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YusTech123?tab=repositories)
[![CKA](https://img.shields.io/badge/CKA-Certified-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#certifications--education)

</div>

## 01 / About me

I'm a DevOps Engineer based in London, working across Azure and AWS infrastructure, automation, CI/CD and live-service operations. My background spans networking, Linux, infrastructure and software engineering.

I'm particularly interested in **cloud security and DevSecOps** — understanding how systems can be compromised, designing appropriate defences and proving those defences work.

> Security is more than a passing scan. It is understanding exposure, identity, reachability and blast radius — and validating the controls that reduce risk.

## 02 / Featured engineering project

### [Cloud-Native Security Lab — Raspberry Pi 5](https://github.com/YusTech123/pi-cloud-security-lab)

[![Container Security CI](https://github.com/YusTech123/pi-cloud-security-lab/actions/workflows/container-ci.yml/badge.svg)](https://github.com/YusTech123/pi-cloud-security-lab/actions/workflows/container-ci.yml)
![Status](https://img.shields.io/badge/Project-Active-176B63?style=flat-square)
![Environment](https://img.shields.io/badge/Environment-Controlled_lab-344D69?style=flat-square)

An end-to-end security engineering lab that takes a Python REST API from source code to a hardened Kubernetes deployment. The emphasis is on realistic attack paths, defence in depth and repeatable security validation, rather than deploying tools for their own sake.

<img src="./assets/lab-architecture.svg" alt="Security lab delivery architecture: source repository, CI and Trivy, registry, K3s application and PostgreSQL" width="100%"/>

#### Security evidence

| Security challenge | Verified lab outcome |
| :--- | :--- |
| Vulnerable container dependencies | Two HIGH findings remediated; configured Trivy gate passed |
| Privileged workloads | Privileged Pod rejected by admission policy |
| Excessive workload privileges | API runs as UID 10001; ServiceAccount token mounting disabled |
| Lateral movement | Unauthorised Pod-to-database connection blocked |
| Excessive database permissions | SELECT allowed; DELETE denied |
| Broken object-level authorisation | Cross-user access changed from HTTP 200 to HTTP 404 after remediation |
| Broken authentication | Missing, invalid and expired JWTs rejected with HTTP 401 |

**Latest documented milestone:** API authentication and ownership checks verified in Kubernetes on 19 December 2026.

[**Explore the architecture and evidence →**](https://github.com/YusTech123/pi-cloud-security-lab) · [CI/CD workflows](https://github.com/YusTech123/pi-cloud-security-lab/actions)

<details>
<summary><b>What I'm working towards next</b></summary>

- Automated security regression testing in CI/CD
- SBOM generation and image signing
- Runtime detection and monitoring
- Further identity hardening and residual-risk assessment

This is a controlled learning environment, not a production security certification.

</details>

## 03 / Engineering toolkit

<table>
<tr><td width="25%"><b>Cloud</b></td><td>
<img alt="Azure" src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge"/>
<img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge"/>
</td></tr>
<tr><td><b>Infrastructure &amp; containers</b></td><td>
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-6447B5?style=for-the-badge&amp;logo=terraform&amp;logoColor=white"/>
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&amp;logo=kubernetes&amp;logoColor=white"/>
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white"/>
<img alt="Helm" src="https://img.shields.io/badge/Helm-183A61?style=for-the-badge&amp;logo=helm&amp;logoColor=white"/>
</td></tr>
<tr><td><b>Delivery &amp; automation</b></td><td>
<img alt="Azure DevOps" src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge"/>
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white"/>
<img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white"/>
</td></tr>
<tr><td><b>Security</b></td><td>
<img alt="Trivy" src="https://img.shields.io/badge/Trivy-235B8C?style=for-the-badge"/>
<img alt="Checkov" src="https://img.shields.io/badge/Checkov-176B63?style=for-the-badge"/>
<img alt="IAM and RBAC" src="https://img.shields.io/badge/IAM_%26_RBAC-344D69?style=for-the-badge"/>
<img alt="NetworkPolicy" src="https://img.shields.io/badge/NetworkPolicy-344D69?style=for-the-badge"/>
</td></tr>
<tr><td><b>Systems &amp; scripting</b></td><td>
<img alt="Linux" src="https://img.shields.io/badge/Linux-283648?style=for-the-badge&amp;logo=linux&amp;logoColor=white"/>
<img alt="Bash" src="https://img.shields.io/badge/Bash-394A43?style=for-the-badge&amp;logo=gnubash&amp;logoColor=white"/>
<img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-315E9E?style=for-the-badge"/>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white"/>
</td></tr>
</table>

## 04 / Selected repositories

| Repository | Focus |
| :--- | :--- |
| [pi-cloud-security-lab](https://github.com/YusTech123/pi-cloud-security-lab) | Cloud-native security, CI/CD controls, Kubernetes hardening and API security |
| [tf-az](https://github.com/YusTech123/tf-az) | Earlier Azure and Terraform work |
| [Bash-Scripts-](https://github.com/YusTech123/Bash-Scripts-) | Earlier shell scripting work |

## 05 / Certifications & education

| Qualification | Issuer |
| :--- | :--- |
| Certified Kubernetes Administrator (CKA) | CNCF / Linux Foundation |
| Azure Administrator Associate (AZ-104) | Microsoft |
| Azure Fundamentals (AZ-900) | Microsoft |
| MSc Software Engineering | University of Westminster |

## 06 / Beyond the terminal

I enjoy sharing technical knowledge, learning from the engineering community and helping others develop their skills. I write about DevOps, cloud infrastructure, Kubernetes and cloud security on [LinkedIn](https://www.linkedin.com/in/yusuf-m-tech/).

---

<div align="center">

**Build securely. Automate consistently. Validate continuously.**

[LinkedIn](https://www.linkedin.com/in/yusuf-m-tech/) · [Repositories](https://github.com/YusTech123?tab=repositories)

</div>
