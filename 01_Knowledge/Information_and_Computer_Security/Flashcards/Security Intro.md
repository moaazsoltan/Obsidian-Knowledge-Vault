---
tags:
  - "#flashcards/ics/security_intro"
aliases: e24db256-470b-4e77-894c-1139c6f57aa1
created: 2025-11-22 13:37:53
modified: 2026-01-07 14:21:33
visit-later: true
parent:
---
## Section: Core Definitions & Security Goals

What is computer security in terms of assets and actions?
?
Computer security is the combined art, science and engineering practice of protecting computer-related assets from unauthorized actions and their consequences, either by preventing such actions or detecting them and recovering from them.
<!--SR:!2025-11-26,1,153-->

What kinds of things are considered “computer-related assets” in computer security?
?
Computer-related assets include data, computer hardware, software, related communications networks, and the physical-world devices and elements they control.
<!--SR:!2025-11-26,1,153-->

Computer security aims to support computer-based services by providing ==security properties that help deliver on expectations==.
<!--SR:!2025-11-26,1,161-->

The three classic core security goals are ==confidentiality, integrity, and availability==.
<!--SR:!2025-11-26,1,153-->

==Confidentiality== is the property that non-public information remains accessible only to authorized parties, whether stored or in transit.
<!--SR:!2025-11-26,1,153-->

==Integrity== is the property that data, software, or hardware remains unaltered, except by authorized parties.
<!--SR:!2025-11-26,1,161-->

==Availability== is the property that information, services, and computing resources remain accessible for authorized use.
<!--SR:!2025-11-26,1,153-->

What is authentication in computer security?
?
Authentication is assurance that a principal, data, or software is genuine relative to expectations arising from appearances or context.
<!--SR:!2025-11-26,1,153-->

==Entity authentication== provides assurances that the identity of a principal involved in a transaction is as asserted.
<!--SR:!2025-11-26,1,153-->

==Data origin authentication== provides assurances that the source of data or software is as asserted and also implies data integrity.
<!--SR:!2025-11-26,1,153-->

How does authentication support accountability?
?
By providing reliable identities for principals involved in actions, authentication enables attribution—indicating to whom an action can be **ascribed**—which is necessary for accountability.
<!--SR:!2025-11-26,1,153-->

What is authorization in computer security?
?
Authorization is the property that computing resources are accessible only by entities that are authorized (e.g., approved by a resource owner or domain administrator), typically enforced through access control mechanisms.
<!--SR:!2025-11-26,1,153-->

What is accountability in computer systems?
?
Accountability is the ability to identify principals responsible for past actions, often using electronically recorded transaction evidence or logs that include identifiers so principals cannot credibly repudiate their actions later.
<!--SR:!2025-11-26,1,152-->

Accountability in computer systems is often achieved through ==transaction evidence or logs that record actions together with principal identifiers==.
<!--SR:!2025-11-26,1,153-->

## Section: Trust, Confidentiality, Privacy & Anonymity

What is the difference between something being “trusted” and “trustworthy”?
?
Something is trustworthy if it deserves our confidence because it reliably meets expectations; something is trusted if it actually has our confidence, whether or not that confidence is deserved.
<!--SR:!2025-11-26,1,161-->

In the bank example, a bank that has reliably returned deposits for centuries is considered ==trustworthy==, while a bank that is believed safe but later goes bankrupt was merely ==trusted==.
<!--SR:!2025-11-26,1,152!2025-11-26,1,172-->

==Confidentiality== involves protecting information to prevent unauthorized disclosure.
<!--SR:!2025-11-26,1,153-->

In information security, ==privacy== focuses more narrowly on personally sensitive information, protecting it and controlling how it is shared.
<!--SR:!2025-11-26,1,161-->

Examples of data commonly associated with privacy concerns include personally sensitive items such as ==contact details, health or tax information, political or religious views, sexual orientation, and consumer or social relationship data==.
<!--SR:!2025-11-26,1,153-->

==Anonymity== is the property that a person’s actions or involvement are not linkable to a public identity.
<!--SR:!2025-11-26,1,153-->

How are confidentiality, privacy, and anonymity related?
?
Confidentiality is broad information protection; privacy focuses on protecting personally sensitive information and controlling its sharing; anonymity aims to prevent actions from being linked to an identifiable individual, and all three can be supported by similar security mechanisms.
<!--SR:!2025-11-26,1,153-->

## Section: Security Policies, Threats, Attacks & Controls

Security is formally defined relative to a ==security policy==, which specifies what is and is not allowed in a system.
<!--SR:!2025-11-26,1,161-->

What is a security policy?
?
A security policy specifies the design intent of a system’s rules and practices—what is and is not (supposed to be) allowed—often including assets, allowed users, allowed means of access, required security services, and system controls.
<!--SR:!2025-11-26,1,153-->

Give two concrete examples of security policies.
?
Examples: (1) A corporate policy that allows authorised employees remote access to regular user accounts via SSH but forbids remote access to the root account.
(2) A password policy requiring passwords to have at least 10 characters including at least two non-alphabetic characters.
<!--SR:!2025-11-26,1,153-->

What is a security attack?
?
An attack is the deliberate execution of one or more steps intended to cause a security violation.
<!--SR:!2025-11-26,1,161-->

In security terminology, a ==vulnerability== is a specific system characteristic (e.g., design flaw, implementation flaw, configuration issue) that can be exploited in an attack.
<!--SR:!2025-11-26,1,161-->

In the context of security, an ==attack vector== is a specific method or sequence of steps by which an attack is carried out to exploit a vulnerability.
<!--SR:!2025-11-26,1,153-->

What is a threat in computer security?
?
A threat is any combination of circumstances and entities that might harm assets, i.e., cause security violations.
<!--SR:!2025-11-26,1,152-->

The source or threat agent behind a potential attack is called an ==adversary== and is often called an ==attacker== once the threat is activated into an actual attack.
<!--SR:!2025-11-26,1,170!2025-11-26,1,153-->

What is the role of security controls and countermeasures?
?
Security controls and countermeasures support and enforce security policies by preventing violations or detecting them in order to react, limit damage, and recover.
<!--SR:!2025-11-26,1,152-->

In the simple house-policy example, an unlocked back door is an example of a ==vulnerability==, and a stranger entering through it to steal a television is an ==attack== using an ==attack vector== of the unlocked door.
<!--SR:!2025-11-26,1,153!2025-11-26,1,153!2025-11-26,1,153-->

In the house example, the policy “no one is allowed in the house unless accompanied by a family member, and only family members can remove objects” describes ==who may enter and who may remove assets==.
<!--SR:!2025-11-27,2,173-->

## Section: Risk, Loss & Risk Management

In this chapter, risk is defined as the ==expected loss due to harmful future events, relative to a set of assets and a fixed time period==.
<!--SR:!2025-11-26,1,152-->

What factors does the risk R = T · V · C equation capture?
?
- T captures threat information (probability that particular threats are instantiated by attackers in a period)
- V represents the existence of vulnerabilities
- C represents asset value and the cost or impact of a successful attack.
<!--SR:!2025-11-26,1,153-->

The alternative risk equation R = P · C uses ==P== to denote the probability that a threat agent takes an action that successfully exploits a vulnerability, and ==C== for the resulting cost.
<!--SR:!2025-11-26,1,153!2025-11-26,1,153-->

Why are precise numerical estimates in quantitative risk assessment rarely possible?
?
Because relevant data on probabilities and losses is scarce and unstable, incidents are infrequent, environments (systems and threats) vary widely, and it is hard to quantify intangible asset values or fully know vulnerabilities and adversaries.
<!--SR:!2025-11-26,1,172-->

==Qualitative risk assessment== focuses on comparing and ranking risks relative to each other instead of computing precise numerical values.
<!--SR:!2025-11-26,1,153-->

A typical qualitative risk matrix rates risk levels based on combining ==impact (cost) categories with probability categories== to assign coded risk scores.
<!--SR:!2025-11-26,1,172-->

What is Annual Loss Expectancy (ALE)?
?
Annual Loss Expectancy is a model where you sum, over all modeled security event types, the product of Fi (estimated annual frequency of events of type i) and Ci (average loss per event of type i).
<!--SR:!2025-11-26,1,153-->

What is the purpose of cost-benefit analysis in security?
?
Cost-benefit analysis compares the total cost of a new defense with the anticipated benefits (such as reduced expected losses) to decide whether the defense is economically justifiable.
<!--SR:!2025-11-26,1,153-->

From a cost-benefit perspective, a defense is unjustifiable if ==its total cost exceeds the anticipated benefits in reduced expected loss==.
<!--SR:!2025-11-26,1,153-->

What key questions are asked during risk assessment?
?
Typical questions include:
(1) What assets are most valuable and what are their values? 
(2) What system vulnerabilities exist? 
(3) What are the relevant threat agents and attack vectors? 
(4) What are the associated estimates of attack probabilities or frequencies?
<!--SR:!2025-11-24,1,193-->

<!--SR:!2025-11-26,1,153-->

Risk management combines the technical activity of ==estimating or identifying major risks== with the business activity of ==deciding how to respond to those risks==.
<!--SR:!2025-11-26,1,153!2025-11-26,1,153-->

What are four common options in risk management?
?
(a) Mitigate risk using technical or procedural countermeasures.
(b) Transfer risk to third parties (e.g., cyber insurance).
(c) Accept risk when that is less costly than mitigation or transfer.
(d) Eliminate risk by decommissioning the system.
<!--SR:!2025-11-26,1,153-->

One challenge in risk assessment is the difficulty of quantifying the value of ==intangible assets such as strategic information or corporate reputation==.
<!--SR:!2025-11-26,1,153-->

## Section: Threat Modeling & STRIDE

What is a threat model?
?
A threat model identifies threats, threat agents, and attack vectors that a target system considers in scope to defend against, including those known from the past or anticipated in the future, and explicitly lists threats considered out of scope.
<!--SR:!2025-11-26,1,161-->

Threat modeling takes into account ==adversary modeling==, which characterizes potential attackers and their capabilities.
<!--SR:!2025-11-26,1,153-->

Diagram-driven threat modeling begins with ==an architectural representation of the system’s components and data flows between them==.
<!--SR:!2026-01-08,1,133-->

In diagram-driven threat modeling, ==trust domains== are regions of the system separated by gateways or controls where different trust assumptions hold.
<!--SR:!2025-11-26,1,201-->

What questions are asked when using diagram-driven threat modeling?
?
We examine each component, communication link, and trust domain, asking “Where can bad things happen?” and “How?”, often guided by following the flow of data for a representative task or transaction.
<!--SR:!2026-01-08,1,133-->

In an attack tree, the ==root node== represents the overall attack goal (e.g., “enter house”).
<!--SR:!2025-11-26,1,153-->

In an attack tree, ==leaf nodes== correspond to specific, concrete attack steps that cannot be further decomposed in the model.
<!--SR:!2025-11-26,1,153-->

In an attack tree, a full attack vector corresponds to ==a path from a leaf node up to the root node==.
<!--SR:!2025-11-26,1,153-->

What is the purpose of attack trees in threat modeling?
?
Attack trees systematically decompose an overall attack goal into alternative subgoals and concrete steps, helping identify and organize possible attack vectors.
<!--SR:!2025-11-26,1,153-->

In threat modeling, checklists represent ==fixed lists of known attacks or issues compiled from past experience, used to systematically check for common problems==.
<!--SR:!2025-11-26,1,153-->

The STRIDE method uses six threat categories: ==Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Escalation of privilege==.
<!--SR:!2025-11-26,1,170-->

In STRIDE, ==spoofing== refers to attempts to impersonate an entity (such as a user or website).
<!--SR:!2025-11-26,1,153-->

In STRIDE, ==tampering== refers to unauthorized alteration of code, stored data, or transmitted packets.
<!--SR:!2025-11-26,1,161-->

In STRIDE, ==repudiation== refers to denying responsibility or authorship for past actions.
<!--SR:!2025-11-26,1,153-->

In STRIDE, ==information disclosure== refers to unauthorized release of data.
<!--SR:!2025-11-26,1,161-->

In STRIDE, ==denial of service== refers to impacting the availability or quality of services by maliciously consuming resources or causing errors.
<!--SR:!2025-11-26,1,153-->

In STRIDE, ==escalation of privilege== refers to gaining higher-level access or permissions, often when malware exploits vulnerabilities to extend its initial foothold.
<!--SR:!2025-11-26,1,153-->

Threat modeling is described as an ==iterative process== that must adapt to new threats, changing environments, and more complete knowledge.
<!--SR:!2025-11-26,1,170-->

Why do static threat models become obsolete over time?
?
Because system environments, configurations, and threat landscapes change, and new vulnerabilities and attack techniques emerge that are not captured in the original model.
<!--SR:!2025-11-26,1,170-->

Two common model–reality gaps in threat modeling are ==invalid assumptions (often misplaced trust)== and ==focusing on the wrong threats==.
<!--SR:!2025-11-27,2,173!2025-11-26,1,153-->

## Section: Security Policy, Analysis & Assurance

Why is saying “this system is secure” incomplete without context?
?
Because security is defined relative to a specific security policy, threat model, and adversary assumptions; without stating these, the claim does not say what protections are provided or against which threats.
<!--SR:!2025-11-26,1,153-->

One outcome scenario is that defenses fail to support the security policy, so ==the security goal is not met even if the policy is adequate==.
<!--SR:!2025-11-26,1,153-->

Another outcome scenario is that defenses correctly enforce a complete policy so that ==the system is secure both relative to the policy and to real-world expectations==.
<!--SR:!2025-11-26,1,153-->

A third outcome scenario is that the formal policy is incomplete, so ==the system is “secure” relative to the formal policy but fails to meet real-world security expectations==.

Security defenses and mechanisms are means to implement ==security policies and services==.61-->

What is security analysis trying to achieve?
?
Security analysis aims to confirm that defenses in place adequately address the threats identified in the threat model, relative to the system’s security policy and requirements.
<!--SR:!2025-11-26,1,153-->

Security analysis is performed in the context of inputs such as the ==adversary model, threat model, and security policy or requirements==.
<!--SR:!2025-11-26,1,153-->

How does security analysis relate to the software development lifecycle?
?
Security analysis and security testing are integrated into the lifecycle, beginning from requirements and design, continuing through implementation and deployment, and feeding back into maintenance, evolution, and vulnerability assessment.
<!--SR:!2025-11-26,1,153-->

In the lifecycle diagram, testing such as ==formal security evaluation and vulnerability assessment== provides confidence in the system’s ability to resist attacks.
<!--SR:!2025-11-26,1,153-->

What key high-level questions guide security design and analysis?
?
(1) What assets are valuable or what are your protection goals?
(2) What potential attacks put them at risk?
(3) How can damaging actions be prevented or managed via prevention, detection, response, and recovery?
<!--SR:!2025-11-26,1,153-->

==Assurance== refers to the confidence we have that implemented protection measures work and that the system is secure within a defined scope.
<!--SR:!2025-11-26,1,153-->

Why is security assurance inevitably incomplete?
?
Because it is practically impossible to exhaustively test all behaviors, prove total absence of vulnerabilities, or perfectly model all real-world threats and system details; thus assurance is always limited in scope and degree.
<!--SR:!2025-11-26,1,153-->

"Insecurity as Bad Functionality” emphasizes that security often aims to ==prevent undesirable behaviors==, which is harder to specify and verify than the presence of new positive functionality.
<!--SR:!2025-11-26,1,172-->

## Section: Design Principles

The principle of ==Simplicity and Necessity== (minimize attack surface) advises keeping systems as simple as possible and including only necessary features to reduce opportunities for attack.
<!--SR:!2025-11-26,1,153-->

The principle of ==Safe Defaults== (fail-safe) favors default configurations that deny access except to explicitly allowed entities, often implemented via allow-lists (whitelists).
<!--SR:!2025-11-26,1,153-->

The principle of ==Open Design== states that security should not depend on secrecy of the design or implementation, aligning with Kerckhoffs’ principle.
<!--SR:!2025-11-26,1,153-->

Why is “security by obscurity” discouraged by the Open Design principle?
?
Because relying on secrecy of design as the main defense is brittle; once details leak, security collapses, whereas designs that remain secure even when public are more robust and reviewable.
<!--SR:!2025-11-26,1,153-->

The principle of ==Complete Mediation== requires that every access to every protected object be checked for authorization, not just the first access.
<!--SR:!2025-11-26,1,152-->

The principle of ==Isolated Compartments== recommends partitioning systems so that a failure or compromise in one compartment does not automatically compromise others.
<!--SR:!2025-11-26,1,172-->

The principle of ==Least Privilege== requires that each user, process, or component be given the minimum privileges needed to perform its tasks, often aligned with the “need-to-know” principle.
<!--SR:!2025-11-26,1,153-->

The principle of ==Modular Design== (separation of duties) encourages splitting responsibilities among independent modules or roles so that no single component holds all power.
<!--SR:!2025-11-26,1,153-->

The principle of ==Small Trusted Bases== suggests minimizing the amount of code and components that must be trusted to enforce security, such as using microkernels.
<!--SR:!2025-11-26,1,153-->

The principle of ==Time Tested Tools== favors using well-vetted, widely scrutinized security mechanisms and libraries instead of untested, custom-built ones.
<!--SR:!2025-11-26,1,153-->

The principle of ==Least Surprise== (usable security) aims for interfaces and behaviors that match user expectations to reduce user errors and security workarounds.
<!--SR:!2025-11-26,1,172-->

The principle of ==User Buy-in== recognizes that users must perceive sufficient benefit from security measures to comply willingly, reducing incentives to bypass them.
<!--SR:!2025-11-26,1,153-->

The principle of ==Sufficient Work Factor== requires that attacks demand enough resources (time, computation, money) that they become impractical for likely adversaries, e.g., against brute-force attacks.
<!--SR:!2025-11-26,1,161-->

The principle of ==Defense-in-depth== advocates multiple, independent layers of defense so that failure of one control does not immediately compromise security.
<!--SR:!2025-11-26,1,153-->

The principle of ==Evidence Production== emphasizes generating logs and other artifacts that can be used for accountability, forensics, and incident response.
<!--SR:!2025-11-26,1,153-->

The principle of ==Data Type Verification== requires checking that data conforms to expected types, formats, and ranges to prevent errors and exploits such as injection.
<!--SR:!2025-11-26,1,153-->

The principle of ==Remnant Removal== (secure erase) requires ensuring that residual data (e.g., on disks or memory) is properly cleared so it cannot be recovered by unauthorized parties.
<!--SR:!2025-11-26,1,153-->

The principle of ==Trust Anchor Justification== states that any root of trust (such as a root CA, hardware root, or core authority) must be carefully evaluated and justified.
<!--SR:!2025-11-26,1,170-->

The principle of ==Independent Confirmation== prefers relying on multiple independent sources or mechanisms to confirm critical security-related information or decisions.
<!--SR:!2025-11-26,1,153-->

The principle of ==Request-Response Integrity== requires ensuring that responses are correctly bound to their corresponding requests and not altered or replayed.
<!--SR:!2025-11-26,1,153-->

The principle of ==Reluctant Allocation== seeks to avoid or tightly control allocation of expensive resources in response to untrusted or potentially malicious input, to resist denial-of-service attacks.
<!--SR:!2025-11-26,1,172-->

Higher-level principles include designing systems with ==Security by Design== (building in security from the start rather than bolting it on later).
<!--SR:!2025-11-26,1,153-->

Another higher-level principle is ==Design for Evolution==, which acknowledges that systems, threats, and requirements change, so designs must accommodate updates and improvements over time.
<!--SR:!2025-11-26,1,161-->

## Section: Why Computer Security Is Hard

One reason computer security is hard is the presence of an ==intelligent, adaptive adversary== who can change tactics in response to defenses.
<!--SR:!2025-11-26,1,153-->

How does defender–attacker asymmetry make security challenging?
?
Defenders must protect all relevant assets and paths, while attackers may succeed by exploiting a single overlooked vulnerability, giving attackers a structural advantage.
<!--SR:!2025-11-26,1,153-->

Security is complicated by ==universal connectivity== and the Internet’s scale, which allow attacks to be launched remotely and at massive scale.
<!--SR:!2025-11-26,1,153-->

Rapid ==pace of technology evolution== and growing software complexity create new vulnerabilities faster than they can be fully understood and mitigated.
<!--SR:!2025-11-26,1,172-->

Why do market economics often work against strong security?
?
Because features and low cost often drive purchasing decisions more than security quality, giving vendors incentives to prioritize functionality and time-to-market over robust security engineering.
<!--SR:!2025-11-26,1,170-->

Several challenges are human factors, including ==user non-compliance, error-inducing design, and non-expert users== who struggle with complex security mechanisms.
<!--SR:!2025-11-26,1,153-->

Managing ==secrets such as cryptographic keys and passwords== is intrinsically difficult at scale and over long periods.
<!--SR:!2025-11-26,1,153-->

Security is often hard because ==security is not designed in from the beginning== but added later, leading to patchwork defenses and legacy exposures.
<!--SR:!2025-11-26,1,153-->

Government policies and actions can complicate security by ==introducing obstacles such as restrictions on cryptography or mandated access mechanisms==.
<!--SR:!2025-11-26,1,153-->
