# DiodeWatch
### AI-Based Detection of Cyber Threats in Unidirectional IP Traffic

## Overview

DiodeWatch is a passive, AI-based cybersecurity monitoring system designed to detect suspicious activities and cyber threats in unidirectional IP network traffic.

It analyses mirrored network traffic without sending data back to the monitored network. The system uses machine learning and statistical techniques to identify threats and generates alerts through a web-based dashboard.

DiodeWatch is designed for environments where network security and one-way data flow are important, such as critical infrastructure, enterprise networks, and security monitoring systems.

## Problem Statement

Traditional network monitoring systems may require two-way communication, which can introduce security risks when monitoring sensitive networks.

DiodeWatch addresses this challenge by analysing only passively collected network traffic. It does not probe devices, block connections, decrypt encrypted traffic, or communicate back with the production network.

## Key Features

- Passive monitoring of unidirectional network traffic.
- PCAP, NetFlow v5, and JSONL input support.
- AI/ML-based cyber threat detection.
- Statistical analysis of network behaviour.
- Detection of multiple types of cyber threats.
- Real-time and replay-based monitoring.
- Web-based dashboard for threat investigation.
- Alerts containing threat class, confidence, severity, and supporting evidence.

## Threats Detected

DiodeWatch is designed to identify the following threats:

1. **DDoS Attacks:** Detects unusual traffic rates and suspicious network activity.
2. **C2 Beaconing:** Identifies periodic communication patterns between infected systems and command-and-control servers.
3. **DGA Domains:** Detects suspicious algorithmically generated domain names.
4. **DNS Tunnelling:** Identifies unusual DNS query patterns.
5. **Malware in Encrypted Sessions:** Uses TLS metadata, packet sizes, and timing patterns without decrypting traffic.
6. **Port Scanning:** Detects suspicious connection attempts across multiple ports or hosts.
7. **Data Exfiltration:** Identifies unusual outbound traffic patterns.

## System Architecture

The DiodeWatch workflow consists of the following stages:

1. **Traffic Ingestion:** Receives passive network traffic from PCAP, NetFlow v5, or JSONL files.
2. **Feature Extraction:** Extracts useful information from network flows and DNS/TLS metadata.
3. **Detection Engine:** Applies machine learning models and statistical techniques to identify suspicious behaviour.
4. **Alert Generation:** Creates structured alerts with threat information and supporting evidence.
5. **Dashboard:** Displays detected threats and provides investigation and analysis views.

**Architecture Flow:**

Production Network → Mirror Port / Data Diode → Read-Only Traffic Ingestion → Feature Extraction → Detection Engine → Dashboard and Alerts

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.10+ |
| Machine Learning | Scikit-learn |
| Numerical Processing | NumPy |
| Model Storage | Joblib |
| Backend | Flask |
| Frontend | HTML, JavaScript, SVG |
| Alert Format | JSON Schema |
| Flow Identification | Community ID |

## Machine Learning Techniques

The project uses a combination of machine learning and statistical detection methods.

- Logistic Regression
- Random Forest
- Statistical anomaly detection

These techniques help identify suspicious network patterns using extracted traffic features.

## Performance Results

The following results were obtained using the project's own synthetic traffic generator:

| Metric | Result |
|---|---:|
| Attack episodes detected in replay | 50/50 |
| Alerts during 20 minutes of benign traffic | 0 |
| Median DDoS detection delay | 1 second |
| Median C2 beacon detection delay | 85 seconds |
| Processing throughput | 2,940 flows/second |
| Packet throughput | 22,167 packets/second |
| Network throughput | 134 Mbps |

**Note:** These results are based on synthetic traffic. Real-world network accuracy has not yet been measured. Performance on unseen threat types remains an area for improvement.

## Security Approach

DiodeWatch follows a read-only monitoring approach:

- No active network probing.
- No return communication to the production network.
- No inline blocking or mitigation.
- No payload decryption.
- Analysis based on passively observed traffic and metadata.

The one-way network restriction is enforced by the monitoring architecture and network equipment, such as a hardware data diode. DiodeWatch itself is the analytics software.

## Future Scope

- Improve detection of previously unseen cyber threats.
- Train and validate models using public datasets such as CTU-13 and CIC-IDS.
- Improve detection of dictionary-based DGA domains.
- Improve detection of new TLS malware profiles.
- Add support for IPFIX and sFlow.
- Improve confidence calibration and false-alert measurement.
- Enhance processing scalability.

## Project Objective

The main objective of DiodeWatch is to provide secure, intelligent, and explainable cybersecurity monitoring for networks where communication must remain unidirectional.

---

**Project Name:** DiodeWatch  
**Domain:** Cybersecurity and Artificial Intelligence  
**Focus:** Passive Network Threat Detection  
