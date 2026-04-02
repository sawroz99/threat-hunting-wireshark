# 🕵️‍♂️ Network Traffic Threat Hunting Report

## 📌 Project Title

**Network Traffic Threat Hunting using Wireshark (PCAP Analysis)**

---

## 🎯 Objective

The objective of this project was to analyze network traffic from a PCAP file using Wireshark to identify potential indicators of compromise (IOCs), detect suspicious communication patterns, and determine whether the system exhibited signs of malware infection or data exfiltration.

---

## 🧠 Hypothesis

> The analyzed system may be infected with malware and could be communicating with an external command-and-control (C2) server.

---

## 🧪 Methodology

The analysis was conducted using **Wireshark** on a Linux environment. The following approach was used:

* Filtered DNS traffic to identify suspicious domain queries
* Investigated external IP communications
* Followed UDP and TCP streams for deeper inspection
* Checked for HTTP POST requests indicating possible data exfiltration
* Analyzed encrypted (TLS) traffic for behavioral patterns such as beaconing

---

## 🔍 Analysis & Findings

### 1. DNS Traffic Analysis

DNS queries were filtered using:

```
dns && dns.flags.response == 0
```

* Multiple legitimate domains were observed (e.g., CDN and web service domains)
* A **suspicious domain** was identified:

> **ml314.com**

#### 🚨 Indicators:

* Domain does not correspond to any known legitimate service
* Appears randomly generated (possible DGA – Domain Generation Algorithm)
* Queried multiple times

---

### 2. Suspicious Domain Investigation

The domain `ml314.com` was further analyzed:

* DNS resolution revealed an external IP address
* Traffic to this IP was isolated using:

```
ip.addr == <resolved IP>
```

#### 🔍 Observations:

* Repeated connections to the same IP
* Consistent communication pattern over time

---

### 3. Communication Behavior (Beaconing Detection)

Although no HTTP POST requests were found, further inspection revealed:

* Repeated outbound connections
* Consistent intervals between connections
* Similar packet sizes

#### 🧠 Interpretation:

This pattern indicates **beaconing behavior**, commonly associated with malware maintaining communication with a C2 server.

---

### 4. Data Exfiltration Analysis

Filter used:

```
http.request.method == "POST"
```

#### Result:

* No HTTP POST-based exfiltration detected

However:

* Presence of **TLS (encrypted traffic)** suggests that data transfer could be occurring in an encrypted format
* This prevents direct inspection of payload contents

---

## 🚨 Indicators of Compromise (IOCs)

| Type     | Value     | Description                                 |
| -------- | --------- | ------------------------------------------- |
| Domain   | ml314.com | Suspicious, non-legitimate domain           |
| Behavior | Beaconing | Repeated communication with external server |
| Protocol | TLS       | Encrypted communication                     |

---

## 📊 Conclusion

The analysis identified a suspicious domain (`ml314.com`) exhibiting characteristics of a potential command-and-control (C2) server.

Although no clear HTTP-based data exfiltration was detected, the presence of **repeated encrypted communication (TLS)** strongly suggests **beaconing behavior**, which is commonly associated with malware infections.

---

## 🛡️ Recommendations

* Block the domain `ml314.com` at the firewall and DNS level
* Investigate the host system for malware infection
* Perform endpoint detection and response (EDR) analysis
* Monitor for similar DNS patterns and beaconing activity
* Implement network intrusion detection systems (NIDS)

---

## 💼 Skills Demonstrated

* Network traffic analysis using Wireshark
* DNS investigation and IOC identification
* TCP/UDP stream analysis
* Detection of beaconing behavior
* Understanding of encrypted traffic limitations
* Threat hunting methodology and reporting

---

## 🚀 Summary

This project demonstrates practical threat hunting skills by identifying suspicious DNS activity, analyzing network behavior, and detecting potential malware communication patterns in a real-world PCAP dataset.
