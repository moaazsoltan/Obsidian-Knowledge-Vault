---
tags:
aliases:
created: 2025-12-06 14:30:55
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
# Intrusion Detect & Prevention Systems Presentation

## Intrusion Detection & Prevention: From Rules to AI

- Intrusion Detection & Prevention Systems (IDS/IPS)
- Postgraduate Cyber Security – [add course code/name]
- [Your Name]
	- Goal: connect classic IDS/IPS concepts with a small AI-based IDS project in my homelab

___

## Why Do We Need IDS/IPS?

- Networks are constantly scanned and probed, even at home
- Firewalls only enforce predefined allow/deny rules
- Attacks can still get through “allowed” ports and protocols
- We need systems that **detect suspicious behaviour** and can **react**

___

## IDS vs IPS – Key Definitions

- **Intrusion Detection System (IDS)**
  - Monitors traffic or host activity
  - Raises alerts when suspicious patterns are seen
- **Intrusion Prevention System (IPS)**
  - Sits inline and can block, drop, or modify traffic
  - Uses detection logic to actively prevent attacks
- Many deployments: IDS + human, or IDS feeding IPS rules

___
## IDS
Tool or Software
Monitors incoming and outgoing network traffic
Detect potential anomalous or suspicious activity
By comparing incoming traffic to suspicious patterns or identifiers drawn from a database of known threats
Once a threat comes in, the system generates an alert so that IT personnel can analyze the threat and decide what to do next
![[Obsidian_Management/attachments/Pasted image 20251208191726.png]]

___
## IPS
Software or hardware-based
Functions at the network layer
Uses traffic analysis to identify and stop any network threats
Its primary goal is to detect and stop harmful traffic before it compromises the security of the system or network
IPS may analyze traffic
In real-time
Identify potential threats
Take action to block
Notifies system admin
Methods:
Signature-based
Anomaly-based
Behavioral-based

![[Obsidian_Management/attachments/Pasted image 20251208192448.png]]
___
## Examples  of intrusions that are detected
- Any attempt to compromise the triad of security (Integrity, Confidentiality, Availability) could be classified as intrusive
___
## Next Gen Firewall

Defining NGFW:
Modern firewalls often fall under the category of 'next-generation firewalls' (NGFW).
No specific definition, but they typically integrate features from various firewall types.
Advanced Features:
NGFWs incorporate deep-packet inspection, surface-level packet inspection, TCP handshake testing, and more.
Enhanced Security Levels:
Offer superior security compared to packet-filtering and stateful inspection firewalls.
Comprehensive Data Monitoring:
Unlike traditional firewalls, NGFWs actively monitor entire data transactions.
Scrutinizes packet headers, packet contents, and sources for heightened security.
Protection Against Advanced Threats:
Specifically designed to prevent sophisticated and evolving security threats.
Addresses challenges such as malware attacks, external threats, and advanced intrusions.


![[Obsidian_Management/attachments/Pasted image 20251208214704.png]]
___
## Firewall
- Simplest form of a system that incorporates both intrusion detection and prevention
- Installed around the edge of corporate networks.  While it does prevent undesired behaviour it can be circumvented and its merely a basic means.
- Computer without a firewall allows open access to external networks.
Accepting all connections, making threat detection impossible.
Incomplete Protection Against Malicious Websites:
Users can access harmful websites, posing internal threat risks.
Deficiency in Guarding Against Virus-Infected Files:
Firewalls lack the ability to protect against files carrying viruses.
Limited Control Over Password Misuse:
Firewalls cannot prevent the misuse of passwords, introducing potential vulnerabilities.
Susceptibility to Misconfigured Security Rules:
Misconfigurations in security rules may compromise firewall effectiveness.
Ineffectiveness Against Non-Technical Threats:
Non-technical threats, such as social engineering, remain unaddressed by firewalls.
Inability to Block Modem-Based Network Access:
Firewalls cannot prevent attackers with modems from accessing internal networks.
Challenges in Securing Already Infected Systems:
Once a system is compromised, firewalls cannot guarantee its security.


![[Obsidian_Management/attachments/Pasted image 20251208193433.png|750]]
___
## Cloud firewall
Definition and Acronym:
A firewall implemented using cloud solutions is termed a Cloud Firewall or Firewall-as-a-Service (FaaS).
Managed by Third-Party Vendors:
Cloud firewalls are typically overseen and operated on the Internet by third-party vendors.
Similarity to Proxy Firewalls:
Similar to proxy firewalls, cloud firewalls operate as proxy servers but are configured based on specific requirements.
Key Advantage: Scalability:
The standout feature of cloud firewalls is scalability.
Absence of physical constraints allows easy scaling based on organizational demand or fluctuating traffic loads.
Adaptability to Demand:
Increased demand prompts the addition of capacity to the cloud server, effectively handling higher traffic loads.
Common Use in Organizations:
Many organizations opt for cloud firewalls to fortify the security of their internal networks or entire cloud infrastructure.

___
## Unified Threat Management (UTM) Firewalls
Defining UTM Firewalls:
UTM Firewalls are specialized devices amalgamating stateful inspection firewall features, anti-virus, and intrusion prevention support.
Emphasis on Simplicity:
Designed to prioritize simplicity and ease of use.
Additional Services:
UTM Firewalls extend beyond core features, incorporating additional services such as cloud management.
Holistic Security Approach:
Provides comprehensive protection against various threats through a unified and integrated approach.

![[Obsidian_Management/attachments/Pasted image 20251208214942.png]]
___
## Types of intrusion detection
week 4 slide 4
___
## IDS misuse vs anomaly
W4 S8
___
## Metrics
W4S11
___
![[Obsidian_Management/attachments/Pasted image 20251208215847.png]]
___
## IDS/IPS Taxonomy – Where They Live

- **Network-based IDS (NIDS)**
  - Monitors traffic at key points (e.g. router, switch SPAN/TAP)
- **Host-based IDS (HIDS)**
  - Runs on servers/endpoints, inspects logs, processes, files
- **Inline vs Passive**
  - Inline → can block (IPS)
  - Passive → only observes and alerts (IDS)
- Real systems often combine multiple sensors

___

## Detection Approaches – How They Decide

- **Signature / Rule-based**
  - Match known attack patterns (e.g. Snort/Suricata rules)
  - Great for known threats, fast, explainable
- **Anomaly-based**
  - Learn what “normal” looks like, flag deviations
- **ML / AI-based**
  - Use models (e.g. artificial neural networks) to classify behaviour
  - Pros: can capture complex patterns
  - Cons: needs data, can be fooled or poisoned, less transparent

___

## IDS/IPS Pipeline – Big Picture

- Typical detection pipeline:
  - **Traffic capture** (packets/flows/logs)
  - **Feature extraction** (turn raw data into numeric features)
  - **Detection engine**
    - Rule-based (signatures)
    - Anomaly / ML-based (e.g. neural network)
  - **Alerts / actions** (log, notify, block)
  - **Storage & analysis** (forensics, tuning)
- My project mainly focuses on **feature extraction + ML detection engine**

___

## Real-World Challenges for IDS/IPS

- **False positives**
  - Too many alerts → alert fatigue, admins start ignoring them
- **False negatives**
  - Missed attacks → very high risk in security
- **Performance & scalability**
  - High traffic rates, many rules, limited resources
- **Encryption**
  - TLS hides payloads; need metadata, flows, or endpoints
- **Evasion tactics**
  - Fragmentation, polymorphism, obfuscation, slow-rate attacks

___

## From Classic IDS to AI-Based IDS

- Why consider ML/AI for IDS?
  - Manually writing rules for every behaviour does **not scale**
  - ML can learn patterns that are hard to express as rules
- But ML introduces new issues:
  - Needs **high-quality labeled data**
  - Vulnerable to **data/model poisoning**
  - Models must adapt to new attack types (concept drift)
- I explored these ideas by building a simple **ANN-based IDS**
  - Using a public dataset (CIC-IDS2017)
  - Deployed in a small homelab on a Debian laptop

___

## Dataset & Features – CIC-IDS2017

- Public intrusion detection dataset with:
  - Mix of normal traffic and multiple attack types
  - Each record represents a connection/flow with many features
- For this project:
  - Focused on **binary classification**: *normal vs attack*
  - Used only a subset of the available features for simplicity
- Feature examples:
  - Connection stats (duration, bytes sent/received, protocol, service)
  - Error indicators (failed logins, suspicious flags)
  - Traffic/host-based rates (counts of connections over time)

___

## ML Pipeline – From CSV to Neural Network

- **Preprocessing**
  - Cleaned and filtered the raw CIC-IDS2017 data
  - Split data into training, validation, and test sets
  - Converted text/categorical fields into numbers using **one-hot encoding**
  - Scaled numeric features where appropriate
- **Model**
  - Simple feed-forward **artificial neural network (ANN)**
  - Several dense layers with non-linear activations (e.g. ReLU)
  - Trained to classify each record as **normal** or **attack**

___

## Model Evaluation (High-Level)

- Trained the ANN on the processed dataset and evaluated on a test set
- Looked at:
  - **Accuracy** on unseen test data
  - **Confusion matrix** (true/false positives, true/false negatives)
  - Class-level metrics (precision, recall, F1-score) for “attack”
- Key points:
  - Model shows reasonable performance but is not perfect
  - False negatives are especially critical (missed attacks)
  - This is a **learning prototype**, not a production-grade IDS

___

## Explainable AI – Understanding the Model

- Used explainability techniques to avoid a “pure black box”
  - Measured **feature importance** to see which inputs matter most
  - Checked if important features match security intuition
- Insights:
  - Certain traffic/host-based statistics strongly influence predictions
  - Helps validate that the model isn’t relying on completely random artefacts
- Benefits:
  - Easier to **trust** and **debug** the model
  - Can guide future feature engineering and rule-writing

___

## Homelab Deployment – Making It Real

- Environment:
  - Simple **Debian-based Dell laptop** in my homelab
  - Runs Docker containers (managed with Komodo) for different components
- Architecture (simplified):
  - Home network traffic mirrored/forwarded to the IDS container
  - Container 1: capture/ingest network data and extract features
  - Container 2: load the trained ANN model and run inference
  - Alerts and logs stored or displayed for inspection
- Allows:
  - Testing on simulated attacks
  - Observing how the system behaves on “real” home traffic

___

## (Optional) Demo – What It Looks Like in Practice

- Plan for a short live or recorded demo:
  - Show the IDS container logs or a simple dashboard
  - Trigger a **simulated attack** (e.g. scan/abnormal traffic pattern)
  - Watch classification/alert output in real time
- Even if live demo fails:
  - Have **screenshots** of:
    - Example alerts
    - Normal vs attack classifications

___

## Limitations, Risks & Future Directions

- **Limitations of this project**
  - Limited feature set and simplified labels
  - Not evaluated under real production traffic conditions
  - Accuracy and false negative rate not sufficient for standalone IPS use
- **ML-specific risks**
  - Training data can be **poisoned** to bias the model
  - Attack patterns change over time → model drift
- **Future improvements**
  - Use more recent / diverse datasets
  - Try other models or ensembles (e.g. combining rules + ML)
  - Integrate with firewalls / tools like Fail2Ban or CrowdSec for automated responses

___

## Food for Thought & Q&A

- Would you trust an **AI-based IPS** to automatically block traffic on a critical network?
- How much **explainability** do we need from AI models in security?
- Who is responsible when an ML-based security system makes a **wrong decision**?
- Thank you – happy to take questions!

