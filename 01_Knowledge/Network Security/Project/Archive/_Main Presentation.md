---
tags:
aliases:
created: 2025-12-08 21:13:55
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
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
	- eXAMPLE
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
## Types of Intrusion Detection Systems
- According to the operation classified into 5 types
	- Network Intrusion Detection System (NIDS)
	- Host Intrusion Detection System (HIDS)
	- Protocol-based Intrusion Detection System (PIDS)
	- Application Protocol-based Intrusion Detection System (APIDS)
	- Hybrid Intrusion Detection System
___
## Detection Approaches - How they Decide

- **Signature / Rule-based**
  - Match known attack patterns (e.g. Snort/Suricata rules)
  - Great for known threats, fast, explainable
- **Anomaly-based**
  - Learn what “normal” looks like, flag deviations

- Anomaly-based Method (Behavior-based)
	- Introduced to detect unknown attacks as new threat is developed rapidly.
	- Establishes a baseline of normal and trustworthy network activity and compares it with traffic to identify anomalies
- Signature-based Method (Misuse)
	- Detects the attacks on the basis of the specific patterns such as the number of bytes or a number of 1s or the number of 0s in the network traffic.
	- It also detects on the basis of the already known attacks
	- The detected patterns in the IDS are known as signatures.
![[Obsidian_Management/attachments/Pasted image 20251208215847.png|500]]
___
## Architecture: Hardware VS Software


___
## Detection Approaches – ML / AI-based

- **ML / AI-based**
  - Use models (e.g. neural networks) to classify behaviour
	  - Behavioural / Anomaly Based
  - Pros: can capture complex patterns
  - Cons: needs data, can be fooled or poisoned, less transparent

___
## Performance Evaluations Metrics
![[Obsidian_Management/attachments/Pasted image 20251208230045.png|400]]

![[Obsidian_Management/attachments/Pasted image 20251208225923.png|400]]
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
___
## Example of Intrusion detect system evasion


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
## Next Gen Firewall
___
## From Classic IDS to AI-Based IDS

- Why consider ML/AI for IDS?
  - Manually writing rules for every behaviour does **not scale**
  - ML can learn patterns that are hard to express as rules
- But ML introduces new issues:
  - Needs **high-quality labelled data**
  - Vulnerable to **data/model poisoning**
  - Models must adapt to new attack types (concept drift)
- I explored these ideas by building a simple **ANN-based IDS**
  - Using a public dataset (CIC-IDS2017)
  - Deployed in a small homelab on a Debian laptop
___
## How does AI learn about data
___
___
## ML in Cybersecurity
______
## Machine Learning
- "Learning is any process by which a system improves performance from experience.” Herbert Simon
- Definition by Tom Mitchell (1998):
	- Machine Learning is the study of algorithms that
	- improve their performance P
	- at some task T
	- with experience E.
	- A well-defined learning task is given by <P,T,E>

___
![[Obsidian_Management/attachments/Pasted image 20251208231508.png|250]]
____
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

## Why IDS / IPS isn't the save all
- Adaptive viruses
- Evolutionary
- AI can also be used maliciously
- 