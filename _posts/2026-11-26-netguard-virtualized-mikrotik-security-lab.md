---
title: "NETGUARD: A Virtualized MikroTik-Based Network Security Lab"
date: 2026-11-26 10:00:00 +0300
categories: [Projects, Blue Team, Network Security]
tags: [MikroTik, Suricata, VLANs, Linux Hardening, WireGuard, Kali Linux]
---

> **Project Type:** Academic Capstone Project (Institute of Software Technologies)
> **Role:** Network Security Engineer / Analyst
> **Tools Used:** MikroTik RouterOS, VirtualBox, Ubuntu Server, Suricata IDS, Kali Linux, Wireshark.

## 📖 Project Overview
Traditional network security environments require dedicated routers and firewalls, which are often too expensive for students or small organizations to practice on. For my final diploma project, I designed and implemented **NETGUARD**, a fully virtualized network security lab built on a MikroTik Cloud Hosted Router (CHR).

The goal was to demonstrate how network segmentation, stateful firewalling, service hardening, and intrusion detection work together to protect an environment—comparing a baseline unfiltered network to a secured network using screenshot evidence.

## 🏗️ Lab Architecture
The environment was built using VirtualBox and consisted of:
*   **MikroTik CHR (RouterOS 7.24.6):** Acting as the central gateway with NAT, DHCP, and stateful firewall rules.
*   **Ubuntu Server:** Hosting SSH, Apache, Samba, and MariaDB.
*   **Kali Linux (x2):** Used for offensive testing from both the Admin VLAN and Staff VLAN.
*   **Segmentation:** Three distinct VLANs (Admin: 10.10.10.0/24, Staff: 10.10.20.0/24, and Server: 10.10.30.0/24).

## 🛠️ Methodology & Execution

### Phase 1: The Baseline (Pre-Firewall)
Before applying security controls, I established a baseline. Using Kali Linux, I performed:
*   Network discovery via **Nmap**.
*   SMB enumeration.
*   Web vulnerability scanning with **Nikto**.
*   SSH and MariaDB connection attempts.

Because the router had an empty filter table, the Staff VLAN could reach critical services (SSH, HTTP, NetBIOS, SMB, and MariaDB) on the Server VLAN. 

### Phase 2: Implementations & Hardening
After identifying the exposure, I implemented several Blue Team controls:
*   **MikroTik Firewall:** Implemented 7 stateful firewall rules (later extended to 9) to restrict inter-VLAN traffic. Staff could no longer reach SSH or MariaDB, but legitimate traffic (like HTTP, SMB, and internet access) was preserved. 
*   **Linux Hardening:** Replaced SSH password authentication with Ed25519 public-key authentication. Configured Samba to restrict access to an authorized group only.
*   **Database Security:** Applied least-privilege MariaDB accounts and enforced **TLS 1.3** encryption for database connections.
*   **Network Detection:** Deployed **Suricata IDS** on the Ubuntu server to monitor traffic. Suricata successfully generated alerts for Nmap reconnaissance scans originating from the Staff VLAN.
*   **Secure Remote Access:** Configured a **WireGuard VPN** terminating on the MikroTik router to provide encrypted administrative access to the Server VLAN.

## 📊 Results & Key Takeaways
By comparing the pre- and post-firewall states, I was able to prove the effectiveness of the controls:
*   `22/tcp` (SSH) and `3306/tcp` (MariaDB) went from **Open** to **Filtered** for the Staff VLAN.
*   Suricata's EVE JSON logs captured and flagged the Nmap scans, proving the value of continuous network monitoring.
*   Firewall rule counters confirmed that the router was actively matching and processing the intended traffic.

**Key Lesson Learned:** Segmentation without firewall rules provides zero protection. A flat network allows any compromised endpoint to pivot to critical servers. Detection (IDS) is the perfect complement to prevention (Firewalls).

## 📥 Read the Full Documentation
This post is a summary of a 70+ page technical report that includes detailed Wireshark captures, firewall configurations, and terminal screenshots. 

👉 **[Click here to view the full NETGUARD Project Documentation (PDF)](https://drive.google.com/file/d/1Dp8f3LINyeIfjdypRQ8JkWzCUi8qdTZe/view?usp=sharing)**
