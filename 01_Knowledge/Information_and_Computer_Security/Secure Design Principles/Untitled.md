---
tags:
aliases:
created: 2025-12-30 19:48:22
modified: 2026-02-09 20:58:27
visit-later: true
parent:
uid:
---
# New Note


1.  P1 SIMPLICITY-AND-NECESSITY
2.  P2 SAFE-DEFAULTS
3.  P3 OPEN-DESIGN
4.  P4 COMPLETE-MEDIATION
5.  P5 ISOLATED-COMPARTMENTS
6.  P6 LEAST-PRIVILEGE
7.  P7 MODULAR-DESIGN
8.  P8 SMALL-TRUSTED-BASES
9.  P9 TIME-TESTED-TOOLS
10. P10 LEAST-SURPRISE
11. P11 USER-BUY-IN
12. P12 SUFFICIENT-WORK-FACTOR
13. P13 DEFENSE-IN-DEPTH
14. P14 EVIDENCE-PRODUCTION
15. P15 DATA-TYPE-VERIFICATION
16. P16 REMNANT-REMOVAL
17. P17 TRUST-ANCHOR-JUSTIFICATION
18. P18 INDEPENDENT-CONFIRMATION
19. P19 REQUEST-RESPONSE-INTEGRITY
20. P20 RELUCTANT-ALLOCATION
21. HP1 SECURITY-BY-DESIGN
22. HP2 DESIGN-FOR-EVOLUTION
23. VERIFY FIRST

## **P1 SIMPLICITY-AND-NECESSITY**
Keep designs as simple and small as possible. Reduce the number of components used, retaining only those that are essential; minimize functionality, favor minimal installs, and disable unused functionality. Economy and frugality in design simplifies analysis and reduces errors and oversights. Configure initial deployments to have non-essential services and applications disabled by default (related to P2).

NOTE. This principle among others supports another broad principle: minimizing attack surface. Every interface that accepts external input or exposes programmatic functionality provides an entry point for an attacker to change or acquire a program control path (e.g., install code or inject commands for execution), or alter data that might do likewise. The goal is to minimize the number of interfaces, simplify their design (to reduce the number of ways they might be abused), minimize external access to them, and restrict such access to authorized parties. Importantly, security mechanisms themselves should not introduce new exploitable attack surfaces.

## **P2 SAFE-DEFAULTS**
Use safe default settings; remember defaults often go unchanged. For access control, deny-by-default. Favor explicit inclusion over exclusion—use whitelists, listing authorized parties (all others being denied), rather than blacklists of parties to be denied access (all others allowed). Design services to be fail-safe, meaning that they fail “closed” (denying access) rather than “open”.

NOTE. A related idea, e.g., for data sent over real-time links, is to encrypt by default using opportunistic encryption—encrypting session data whenever supported by the receiving end. In contrast, default encryption is not generally recommended in all cases for stored data, as the importance of confidentiality must be weighed against the complexity of long-term key management and the risk of permanent loss of data if encryption keys are lost; for session data, immediate decryption upon receipt at the endpoint recovers cleartext.

## **P3 OPEN-DESIGN**
Do not rely on secret designs, attacker ignorance, or security by obscurity. Invite and encourage open review and analysis. Example: undisclosed cryptographic algorithms are now widely discouraged—the Advanced Encryption Standard was selected from a set of public candidates by open review. Without contradicting this, leverage unpredictability where advantageous, as arbitrarily publicizing tactical defense details is rarely beneficial (there is no gain in advertising to thieves that you are on vacation, or posting house blueprints). Be reluctant to leak secret-dependent error messages or timing data, lest they be useful to attackers.

NOTE. This principle is related to Kerckhoffs’ principle—a system’s security should not rely upon the secrecy of its design details.

## **P4 COMPLETE-MEDIATION**
For each access to every object, and ideally immediately before the access is to be granted, verify proper authority. Verifying authorization requires authentication (corroboration of an identity), checking that the associated principal is authorized, and checking that the request has integrity (it must not be modified after being issued by the legitimate party—cf. P19).

## **P5 ISOLATED-COMPARTMENTS**
Compartmentalize system components using strong isolation structures that prevent cross-component communication or leakage of information and control. This limits damage when failures occur, and protects against escalation of privileges (Chapter 6); P6 and P7 have similar motivations. Restrict authorized cross-component communication to observable paths with defined interfaces to aid mediation, screening, and use of chokepoints. Examples of containment means include: process and memory isolation, disk partitions, virtualization, software guards, zones, gateways and firewalls.

NOTE. Sandbox is a term used for mechanisms offering some form of isolation.

## **P6 LEAST-PRIVILEGE**
Allocate the fewest privileges needed for a task, and for the shortest duration necessary. For example, retain superuser privileges (Chapter 5) only for actions requiring them; drop and reacquire privileges if needed later. Do not use a Unix _root_ account for tasks doable with regular user privileges. This reduces exposure, and limits damage from the unexpected. P6 complements P5 and P7.

Note. This principle is related to the military _need-to-know_ principle--access to sensitive information is granted only if essential to carrying out one's official duties.

## **P7 MODULAR-DESIGN**
Avoid designing monolithic modules that concentrate large privilege sets in single entities; favor object-oriented and finer-grained designs (e.g., Linux _capabilities_) segregating privileges across smaller units, multiple processes or distinct principals. P6 provides guidance where monolithic designs already exist.

Note. This principle is related to the financial accounting principle of _separation of duties_--related duties are assigned to independent parties so that an _insider attack_ requires collusion. This also differs from requiring _multiple authorizations_ from distinct parties (e.g., two keys or signatures to open a safety-deposit box or authorize large-denomination cheques), a generalization of which is _thresholding_ of privileges--requiring \(k\) of \(t\) parties (\(2\leq k\leq t\)) to authorize an action.

## **P8 SMALL-TRUSTED-BASES**
Strive for small code size for components that must be trusted, i.e., components on which a larger system strongly depends for security. Example 1: high-assurance systems centralize critical security services in a minimal core operating system _microkernel_ (cf. Chapter 5 end notes), whose smaller size allows efficient concentration of security analysis. Example 2: cryptographic algorithms separate mechanisms from secrets, with trust requirements reduced to a _secret key_ changeable at far less cost than the cryptographic algorithm itself.

Note. This principle is related to the _minimize-secrets_ principle--secrets should be few in number. One motivation is to reduce management complexity.

## **P9 TIME-TESTED-TOOLS**
Rely wherever possible on time-tested, expert-built security tools including protocols, cryptographic primitives and toolkits, rather than designing and implementing your own. History shows that security design and implementation is difficult to get right even for experts; thus amateurs are heavily discouraged (_don't reinvent a weaker wheel_). Confidence increases with the length of time mechanisms and tools have survived (sometimes called _soak testing_).

Note. This principle's underlying reasoning is that a widely used, heavily scrutinized mechanism is less likely to retain flaws than many independent, scantly reviewed implementations. Thus using crypto libraries like OpenSSL, that are well-known, is encouraged. Less understood is an older _least common mechanism_ principle: minimize the number of mechanisms (shared variables, files, system utilities) shared by two or more programs and depended on by all. It recognizes that interdependencies increase risk. _Code diversity_ can also reduce impacts of single flaws.

## **P10 LEAST-SURPRISE**
Design mechanisms, and their user interfaces, to behave as users expect. Align designs with users' mental models of their protection goals, to reduce user mistakes. Especially where errors are irreversible (e.g., sending confidential data or secrets to outside parties), tailor to the experience of target users; beware designs suited to trained experts but unintuitive or triggering mistakes by ordinary users. Simpler, easier-to-use (i.e., usable) mechanisms yield fewer surprises.

## **P11 USER-BUY-IN**
Design security mechanisms that users are motivated to use, to promote regular cooperative use; and so that users' path of least resistance is a safe path. Seek design choices that illuminate benefits, improve user experience, and minimize inconvenience. Mechanisms viewed as time-consuming, inconvenient or without perceived benefit encourage bypassing and non-compliance. Example: a subset of Google gmail users voluntarily use a two-step authentication scheme, which augments basic passwords by one-time passcodes sent to the user's phone.

## **P12 SUFFICIENT-WORK-FACTOR**
For mechanisms susceptible to direct work-factor calculation, design the security mechanism so that the work cost to defeat it clearly exceeds the resources of expected attackers. Use defenses suitably strong to protect against anticipated classes of adversaries. Example 1: random cryptographic keys must be long enough that they cannot be found by brute-force search. Example 2: user-chosen passwords should be disallowed if they are so weak that a small number of guesses yields a non-negligible chance of success.

## **P13 DEFENSE-IN-DEPTH**
Build defenses in multiple layers backing each other up, forcing attackers to defeat independent layers. Avoid single points of failure. If an individual layer relies on several defense segments, design each to be comparably strong ("equal-height fences") and strengthen the weakest segment first (smart attackers jump the lowest bar or break the weakest link). As a design assumption, assume some defenses will fail on their own due to errors, and that attackers will defeat others more easily than expected or entirely bypass them.

## **P14 EVIDENCE-PRODUCTION**
Record system activities through event logs and by other means to promote accountability, help understand and recover from system failures, and support intrusion detection tools. Example: robust audit trails complement forensic analysis tools, to help reconstruct events related to intrusions and criminal activities. In many cases, mechanisms that facilitate attack detection and evidence production may be more cost-effective than outright prevention.

## **P15 DATA-TYPE-VERIFICATION**
Verify that all received data conforms to expected or assumed properties. If data input is expected, ensure that it cannot be processed as code by subsequent components. Example: this may be part of input sanitization and canonicalization (e.g., of fragmented packets or encoded characters in URLs) to address code injection and command injection attacks (Chapter 9).

## **P16 REMNANT-REMOVAL**
On termination of a session or program, remove all traces of sensitive data associated with a task, including secret keys and any remnants recoverable from secondary storage, RAM and cache memory. Note that common file deletion removes directory entries, whereas secure deletion aims to make file content unrecoverable even by forensic tools. Related to remnant removal, beware that while a process is active, information may leak elsewhere by side channels.

## **P17 TRUST-ANCHOR-JUSTIFICATION**
Ensure or justify confidence placed in any base point of assumed trust, especially when mechanisms iteratively or transitively extend trust from a base point (such as a trust anchor in a browser certificate chain, Chapter 8). More generally, verify trust assumptions where possible, with extra diligence at registration, initialization, software installation, and starting points in the lifecycle of a software application, security key or credential.

## **P18 INDEPENDENT-CONFIRMATION**
Use simple, independent cross-checks to increase confidence in code or data, especially when it is potentially provided by outside domains or over untrusted channels. Example: integrity of downloaded software applications or public keys can be confirmed (Chapter 8) by comparing a locally computed cryptographic hash (Chapter 2) of the item to a “known-good” hash obtained over an independent channel (voice call, text message, widely trusted site).

## **P19 REQUEST-RESPONSE-INTEGRITY**
Verify that responses match requests in name resolution protocols and other distributed protocols. Their design should detect message alteration or substitution, and include cryptographic integrity checks that bind steps to each other within a given transaction or protocol run; beware protocols lacking authentication. Example: a certificate request specifying a unique subject name or domain expects in response a certificate for that subject; this field in the response certificate should be cross-checked against the request.

## **P20 RELUCTANT-ALLOCATION**
Be reluctant to allocate resources or expend effort in interactions with unauthenticated, external agents. For processes or services with special privileges, be reluctant to act as a conduit extending such privileges to unauthenticated (untrusted) agents. Place a higher burden of proof of identity or authority on agents that initiate a communication or interaction. (A party initiating a phone call should not be the one to demand: Who are you?) Failure to follow this principle facilitates various denial of service attacks (Chapter 11).
NOTE. Reluctance also arises in P3, in terms of leaking data related to secrets.

## **HP1 SECURITY-BY-DESIGN**
Build security in, starting at the initial design stage of a development cycle, since secure design often requires core architectural support absent if security is a late-stage add-on. Explicitly state the design goals of security mechanisms and what they are not designed to do, since it is impossible to evaluate effectiveness without knowing goals. In design and analysis documents, explicitly state all security-related assumptions, especially related to trust and trusted parties (supporting P17); note that a security policy itself might not specify assumptions.

## **HP2 DESIGN-FOR-EVOLUTION**
Be mindful of evolution when designing base architectures, mechanisms, and protocols. Example: design systems with algorithm agility, so that upgrading a crypto algorithm (e.g., encryption, hashing) is graceful and does not impact other system components. A related management process is to regularly re-evaluate the effectiveness of security mechanisms, in light of evolving threats, technology, and architectures—being ready to update designs as needed.

## **VERIFY FIRST**
The diplomatic maxim “trust but verify” suggests that given assertions by foreign diplomats whom you don’t actually trust, one should feign trust while slightly cross-checking for yourself. In computer security, the rule is better stated as: _verify first (before trusting)._ Design principles related to this idea include: COMPLETE-MEDIATION (P4), DATA-TYPE-VERIFICATION (P15), TRUST-ANCHOR-JUSTIFICATION (P17), and INDEPENDENT-CONFIRMATION (P18).