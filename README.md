# 🔐 Cybersecurity Vulnerability Assessment Project

This project demonstrates practical cybersecurity skills — from **network scanning** to **vulnerability assessment** and **remediation** — using tools like **Nmap** and **OpenVAS** within a virtualized lab environment.

---

## 📘 Project Overview

This repository documents my hands-on cybersecurity project that covers the complete workflow of identifying, analyzing, and mitigating vulnerabilities in a controlled lab setup.

**Key Topics Covered:**
1. Introduction to Cybersecurity & Lab Setup (VirtualBox + VMs)
2. Nmap Basics & Network Scanning Techniques
3. OpenVAS Setup & Initial Vulnerability Scanning
4. Analyzing OpenVAS Reports
5. Severity Classification (CVSS Scores, CVEs)
6. Reporting Standards & Documentation
7. Remediation Techniques (Patch Management & Configuration Changes)

---

## 🧠 Learning Objectives

- Understand the fundamentals of network and system security.
- Learn how to perform **network reconnaissance** using Nmap.
- Conduct **vulnerability assessments** using OpenVAS.
- Interpret **CVSS Scores** and **CVE Identifiers**.
- Apply **remediation and patch management** strategies.
- Document and report vulnerabilities effectively.

---

## ⚙️ Lab Environment Setup

| Component | Description |
|------------|--------------|
| **Host OS** | Windows 11 / Linux |
| **Virtualization Tool** | Oracle VirtualBox |
| **Virtual Machines** | Kali Linux (attacker) <br> Metasploitable2 / Ubuntu Server (target) |
| **Network Mode** | Internal Network / Host-Only Adapter |

### 🧩 Setup Steps
1. Install VirtualBox and import the required VMs.  
2. Configure network adapters for internal communication.  
3. Ensure both attacker and target VMs can ping each other.  
4. Install and update **Nmap** and **OpenVAS** on the attacker machine.  

---

## 🔍 Nmap — Network Scanning Techniques

### Basic Host Discovery
```bash
nmap -sn 192.168.56.0/24
