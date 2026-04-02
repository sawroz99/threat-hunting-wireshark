# 🕵️ Network Traffic Threat Hunting (Wireshark Project)

## 📌 Overview

This project demonstrates threat hunting techniques using Wireshark to analyze PCAP files and identify potential malware activity.

## 🎯 Objective

To detect suspicious DNS queries, identify malicious communication, and analyze potential data exfiltration patterns.

## 🛠️ Tools Used

* Wireshark
* Kali Linux
* PCAP (Malware Traffic Analysis dataset)

## 🔍 Key Findings

* Identified suspicious domain: **ml314.com**
* Detected repeated communication (beaconing behavior)
* Observed encrypted traffic (TLS) to external server

## 🚨 Indicators of Compromise (IOCs)

* Domain: ml314.com
* Behavior: Beaconing
* Protocol: TLS

## 🧠 Skills Demonstrated

* Network traffic analysis
* DNS investigation
* Threat hunting methodology
* Malware behavior analysis

## 📊 Report

Detailed analysis available in [`report.md`](./report.md)

## 📸 Screenshots

See `/screenshots` folder for Wireshark analysis visuals.

## 🚀 Outcome

This project highlights the ability to detect suspicious network activity and analyze potential malware communication in real-world traffic.
