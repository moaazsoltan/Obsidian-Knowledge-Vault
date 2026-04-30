---
aliases: d3b3d5b1-f3b8-44e5-b20b-01268ae29a88
modified: 2026-02-09 20:58:13
---
# Malware: Bots and Botnets

## Definitions
- **Bot (Zombie Computer)**: 
  - A device infected with malware allowing remote control by an attacker
  - Operates silently without owner's knowledge

- **Botnet**:
  - A network of compromised bots under centralized control
  - Used for large-scale malicious operations

## Key Characteristics
- **Scale**: Can encompass millions of devices
- **Stealth**: Designed to avoid detection
- **Persistence**: Often maintain long-term control
- **Modular**: Can download additional malware

## Common Uses
1. Distributed Denial of Service (DDoS) attacks
2. Mass spam/phishing campaigns
3. Cryptocurrency mining
4. Credential stuffing attacks
5. Malware distribution hub

## Propagation Methods
```mermaid
graph TD
    A[Exploit Kits] --> B[Bot Infection]
    C[Phishing] --> B
    D[Brute Force Attacks] --> B
    E[Malvertising] --> B
```

## Examples
**Andromeda malware** – The Andromeda botnet was associated with 80 different malware families. It grew so large that it was at one point infecting a million new machines a month, distributing itself via social media, instant messaging, spam emails, exploit kits, and more. The operation was taken down by the FBI, Europol's European Cybercrime centre, and others in 2017 – but many PCs continued to be infected.

**Mirai** – In 2016, a massive DDoS attack left much of the US East Coast without internet access. The attack, which authorities initially feared was the work of a hostile nation-state, was caused by the Mirai botnet. Mirai is a type of malware that automatically finds [Internet of Things](https://www.kaspersky.com/resource-center/threats/internet-of-things-security-risks) (IoT) devices to infect and conscripts them into a botnet. From there, this IoT army can be used to mount DDoS attacks in which a firehose of junk traffic floods a target's servers with malicious traffic. [Mirai continues to cause trouble today](https://www.techradar.com/news/millions-of-home-routers-could-be-hacked-by-this-simple-bug).