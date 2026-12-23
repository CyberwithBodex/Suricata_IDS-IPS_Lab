# Deployment, Detection, and Prevention of Network Intrusions & DDoS Attacks Using Suricata IDS/IPS

A hands-on implementation of signature-based **Intrusion Detection (IDS)**, controlled attack traffic simulation with **hping3**, and inline **Intrusion Prevention (IPS)** via Linux Netfilter `NFQUEUE`.

---

## 1. Executive Summary & Objectives
Enterprise networks face constant reconnaissance (port scans) and volumetric availability attacks (DDoS floods). This project demonstrates the end-to-end deployment of **Suricata** on a Kali Linux sensor node within an isolated `/28` lab subnet—progressing from passive monitoring (**IDS**) to active inline traffic blocking (**IPS**).

**Core Objectives:**
- Deploy and configure Suricata in **IDS mode** on the Target Kali host (`172.20.10.2/28`) with custom network variables (`HOME_NET` and `EXTERNAL_NET`).
- Author custom detection signatures (`local.rules`) using `threshold` tracking to catch TCP SYN port scans, SYN floods, UDP floods, and ICMP echo floods without excessive false positives.
- Simulate attacks from an Attacker Kali host (`172.20.10.5/28`) using `hping3` and verify real-time alerts in `fast.log` and `eve.json`.
- Transition Suricata into inline **IPS mode** using `iptables` `NFQUEUE` and `drop` rules (`ips.rules`) to actively mitigate flood traffic.
---
## 2. Lab Environment & Network Topology
The lab runs inside an isolated `172.20.10.0/28` subnet (usable range: `172.20.10.1` – `172.20.10.14`) to keep all simulated flood traffic strictly contained.

| Node Role | OS | IPv4 Address / CIDR | Subnet Mask | Primary Function |
| :--- | :--- | :--- | :--- | :--- |
| **Target Sensor** | Kali Linux | `172.20.10.2/28` | `255.255.255.240` | Runs Suricata IDS/IPS engine, logs alerts & drops floods |
| **Attacker Node** | Kali Linux | `172.20.10.5/28` | `255.255.255.240` | Executes `hping3` port scans and SYN/UDP/ICMP floods |

### Baseline Connectivity Verification
```bash
# On Target Kali (172.20.10.2) — Identify active network interface
ip -br addr

# On Attacker Kali (172.20.10.5) — Verify Layer 3 reachability to Target
ping -c 4 172.20.10.2
```
<img width="470" height="161" alt="image" src="https://github.com/user-attachments/assets/aa688e7f-05ed-4222-a696-c5822bcf380d" />

### Installation,Verification and Configuration Status 
<img width="470" height="361" alt="image" src="https://github.com/user-attachments/assets/ab6ffc04-eec2-4c4c-87db-fc685d7f1113" />
<img width="470" height="133" alt="image" src="https://github.com/user-attachments/assets/8a1794a5-3ffc-4d54-aef6-117308bb563f" />
<img width="470" height="184" alt="image" src="https://github.com/user-attachments/assets/eac1fe92-c37a-47da-96cd-f9b8e308d038" />

### IDS (Port scan,DDOS,UDP,ICMP)
<img width="467" height="107" alt="image" src="https://github.com/user-attachments/assets/499320cc-838c-4e4d-8a61-055362c15028" />
<img width="470" height="95" alt="image" src="https://github.com/user-attachments/assets/523b406f-623a-4800-9386-2b49874807e8" />
<img width="470" height="98" alt="image" src="https://github.com/user-attachments/assets/db7b6b7e-aafe-4d25-8e5b-c34868d60762" />
<img width="469" height="105" alt="image" src="https://github.com/user-attachments/assets/87062ab5-1000-4dec-9d40-e809e5237581" />

### IPS Configuration and Tests
<img width="359" height="88" alt="image" src="https://github.com/user-attachments/assets/cdab3e13-679a-4ec1-862f-f7a22af50186" />
<img width="169" height="222" alt="image" src="https://github.com/user-attachments/assets/7fdbb666-5184-43f4-a7a0-84a4b70fbd3f" />
<img width="469" height="60" alt="image" src="https://github.com/user-attachments/assets/143f895b-9770-4b2a-b383-6e8d90f7e90f" />
<img width="470" height="81" alt="image" src="https://github.com/user-attachments/assets/83bee361-195f-4a7b-b122-7c856685ce24" />

## 3. Conclusion & Key Takeaways
This lab successfully demonstrated how to deploy **Suricata** on a Kali Linux sensor node (`172.20.10.2/28`) to move from passive threat detection (**IDS mode**) to active inline prevention (**IPS mode**).

- **Detection (IDS):** Custom threshold-based signatures in `local.rules` accurately caught simulated TCP SYN port scans as well as SYN, UDP, and ICMP floods from `172.20.10.5/28` without flooding the logs.
- **Prevention (IPS):** Routing traffic through `iptables` `NFQUEUE` with `drop` rules in `ips.rules` actively discarded malicious flood packets (`[Drop]` events in `fast.log`).
- **Real-World Relevance:** In a SOC environment, pairing custom signatures with `fail-open: yes` and clean threshold tuning helps balance security visibility with network availability.











