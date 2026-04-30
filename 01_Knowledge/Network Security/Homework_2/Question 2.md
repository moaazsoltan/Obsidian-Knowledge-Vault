---
tags:
aliases:
created: 2025-12-24 20:27:53
modified: 2025-12-24 23:45:03
visit-later: true
parent:
uid:
---
## Question 2 — Active attacker obtains $SQN_B$

### Observation
The “encryption” is a reused XOR pad:
$$C = E(K_A,SQN_B)= f(K_A)\oplus SQN_B.$$
If an attacker learns one valid plaintext $SQN_B$ corresponding to one observed $C$, then:
$$f(K_A)=C\oplus SQN_B,$$
and thereafter every observed $SQN_B$ is recoverable as:
$$SQN_B = C\oplus f(K_A).$$

### How an active attacker gets $SQN_B$
1. The attacker repeatedly initiates runs with $B$ (by sending $E_{pk_B}(A)$) to force $B$ to output tuples $(R_i, MAC_i, C_i)$ while $SQN_B$ increments by 1 each run.
2. The attacker forwards one captured response to $A$. If $A$ accepts, then by the protocol’s freshness check:
$$SQN_A < SQN_B < SQN_A + \delta,$$
so the unknown $SQN_B$ lies in a window of size at most $\delta$.
3. Offline, the attacker brute-forces only that window. For each candidate $s\in(SQN_A, SQN_A+\delta)$, compute a candidate mask:
$$k = C\oplus s.$$
4. Use another ciphertext from the *next* run, $C'$, to validate the candidate via the “+1 per run” property:
$$C' \oplus k \stackrel{?}{=} s+1.$$
Only the correct $s$ makes the increment relation consistent.
5. Once $s$ is found, the attacker has obtained $SQN_B=s$, and also learns $f(K_A)=k$, enabling decryption of any other observed $SQN_B$ as $SQN_B=C\oplus f(K_A)$.

### Why it works
This works because $f(K_A)$ is reused as a fixed XOR mask (pad reuse) and the protocol restricts valid $SQN_B$ to a small acceptance window, making the offline recovery feasible.


____
#### Relevant notation
- Shared key: $K_A$
- B’s sequence number (counter): $SQN_B$
-  Sequence number “Encryption”:
  - $E(K_A, SQN_B) = f(K_A)\oplus SQN_B$
- Protocol (one run):
  1. $A \rightarrow B$: $E_{pk_B}(A)$
  2. $B \rightarrow A$: $R,\; MAC(K_A,(R,SQN_B)),\; C$ where $C=E(K_A,SQN_B)=f(K_A)\oplus SQN_B$
  3. B updates: $SQN_B \leftarrow SQN_B + 1$

#### Attack Approach
- The “encryption” is a **fixed XOR mask**: the same value $f(K_A)$ is reused every time.
- If an attacker can learn **one** **plaintext** $SQN_B$ for **one** **ciphertext** $C$, then:
  - $f(K_A)=C\oplus SQN_B$
  - After this point every $SQN_B$ is recoverable: $SQN_B = C \oplus f(K_A)$
- Because $SQN_B$ is a increments by 1 each run, an *active* attacker can force B to emit multiple ciphertexts for consecutive counter values and solve for $SQN_B$ offline (because they can predict $SQN_B$ due to its sequential design).
- So ultimate the attack must simply do the following:
	- The attacker can start protocol runs with B repeatedly (they only need $pk_B$ to send $E_{pk_B}(A)$).
	- The attacker starts runs back-to-back so B outputs **consecutive** sequence numbers.

#### Attack Steps
1. Attacker initiates $m+1$ runs with B in quick succession and records the ciphertext part each time:
   - $C_0, C_1, \dots, C_m$
2. Because B increments the counter each run:
   - $SQN_{B,i} = SQN_{B,0} + i$
   - and $C_i = f(K_A)\oplus SQN_{B,i} = f(K_A)\oplus (SQN_{B,0}+i)$
1. Offline search for the correct starting counter value $SQN_{B,0}$ :
   - For each candidate $s$ in the plausible range for $SQN_{B,0}$ (e.g., within the freshness window/expected counter range):
     1) Compute a candidate mask: $k = C_0 \oplus s$  
     2) Check consistency on the next samples (b brute Force approach):
        - Does $C_1 \oplus k = s+1$?
        - Does $C_2 \oplus k = s+2$?
        - ...
        - Does $C_m \oplus k = s+m$?
     3) Only the correct $s$ will satisfy *all* these equations.
4. Once the correct $s$ is found:
   - Recover $f(K_A)=k=C_0\oplus s$
   - Recover B’s current sequence number in any observed run:
     - $SQN_{B,i} = C_i \oplus f(K_A)$
   - So the attacker has obtained $SQN_B$.

#### Conclusion
This is essentially a comparable to a two time pad with an attached counter which adds an element predictablility. This is because $E(K_A,SQN_B)=f(K_A)\oplus SQN_B$ reuses a fixed XOR mask and $SQN_B$ is a predictable incrementing counter, an active attacker can collect multiple consecutive ciphertexts and uniquely solve for $SQN_B$ (and then $f(K_A)$), allowing decryption of $SQN_B$ values.