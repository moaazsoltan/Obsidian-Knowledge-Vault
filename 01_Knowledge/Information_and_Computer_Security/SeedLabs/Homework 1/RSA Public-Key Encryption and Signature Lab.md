---
tags:
aliases: 67751c4b-18bf-4acf-b6e4-09f46ac75feb
created: 2025-11-01 14:09:43
modified: 2026-02-09 14:21:13
visit-later: true
parent:
---
# `= this.file.name`

Source use to review RSA: https://seedsecuritylabs.org/Labs_20.04/Files/Crypto_RSA/Crypto_RSA.pdf


> [!QUOTE] RSA
> RSA (Rivest–Shamir–Adleman) is one of the first public-key cryptosystems and is widely used for secure communication. The RSA algorithm first generates two large random prime numbers, and then use them to generate public and private key pairs, which can be used to do encryption, decryption, digital signature generation, and digital signature verification. The RSA algorithm is built upon number theories, and it can be quite easily implemented with the support of libraries.

___
> Temporary memory context (memory buffers) are needed to give big number libraries scratch space for intermediate results of a computation.

___
## RSA Theoretical Outline
# RSA Overview

## 1. Key Generation
1. Pick two large primes:  
   $p$ and $q$
2. Compute:  
   $n = p \times q$
   → $n$ is part of both the public and private keys.
3. Compute **Euler’s Totient** (number of elements in the group):  
   $\varphi(n) = (p - 1)(q - 1)$
4. Pick a number $e$ such that:  
   $1 < e < \varphi(n)$  
   $\gcd(e, \varphi(n)) = 1$
   → This becomes the **public exponent**.
5. Compute $d$, the modular inverse of $e$:  
   $d \times e \equiv 1 \pmod{\varphi(n)}$
   → $d$ is the **private exponent**.
**Public key:** $(e, n)$  
**Private key:** $(d, n)$

---
## 2. Encryption / Decryption

- **Encrypt:**  
  $c = m^e \bmod n$
- **Decrypt:**  
  $m = c^d \bmod n$
Because $d$ was chosen as the modular inverse of $e$,  
$m^{ed} \bmod n = m$

---
## 3. Digital Signatures
- **Sign:**  
  $s = m^d \bmod n$
- **Verify:**  
  $m = s^e \bmod n$
Same math, just reversed roles of $e$ and $d$.

---
## 4. Key Idea

- $e$ is **public** → anyone can encrypt or verify  
- $d$ is **private** → only the key owner can decrypt or sign

___
## Task 1

### Task outline
Let p, q, and e be three prime numbers. Let n = p*q. We will use (e, n) as the public key. Please calculate the private key d. The hexadecimal values of p, q, and e are listed in the following. It should be noted that although p and q used in this task are quite large numbers, they are not large enough to be secure. We intentionally make them small for the sake of simplicity. In practice, these numbers should be at least 512 bits long (the one used here are only 128 bits).
### Parameters
p = F7E75FDC469067FFDC4E847C51F452DF 
q = E85CED54AF57E53E092113E62F436F4F 
e = 0D88C
$n = p\times q$
$\varphi(n) = (p - 1)(q - 1)$
$d \times e \equiv 1 \pmod{\varphi(n)}$

![[Obsidian_Management/attachments/Pasted image 20251101152844.png]]

## Task 2: Encrypting a message
### Converting message to hexadecimal
```python
# Python text to hex conversion

print("A top secret!".encode("utf-8").hex())
```
##### Converted string
![[Obsidian_Management/attachments/Pasted image 20251101154026.png|750]]
```bash
[11/01/25]seed@VM:~/.../RSA$ python3 txt_to_hex
4120746f702073656372657421
[11/01/25]seed@VM:~/.../RSA$ 
```
$m=$ 4120746f702073656372657421

### Encryption
**Encrypt:**  $c = m^e \bmod n$

n = DCBFFE3E51F62E09CE7032E2677A78946A849DC4CDDE3A4D0CB81629242FB1A5 
e = 010001 (this hex value equals to decimal 65537) 
M = A top secret! = 4120746f702073656372657421
d = 74D806F9F3A62BAE331FFE3F0A68AFE35B3D2E4794148AACBC26AA381CD7D30D

$c = 4120746f702073656372657421^{010001} \bmod DCBFFE3E51F62E09CE7032E2677A78946A849DC4CDDE3A4D0CB81629242FB1A5$
$c=$ 
### Decryption
$m = c^d \bmod n$

### Code implementation
```python
# Task2.py
n = int("DCBFFE3E51F62E09CE7032E2677A78946A849DC4CDDE3A4D0CB81629242FB1A5", 16)
e = int("010001", 16)
m = int("4120746f702073656372657421", 16)  # "A top secret!" in hex
d = int("74D806F9F3A62BAE331FFE3F0A68AFE35B3D2E4794148AACBC26AA381CD7D30D", 16)
c = pow(m, e, n)
print("Encrypted text: ", hex(c)[2:]) 
print("Decrypted Text: ", hex(pow(c,d,n))[2:])

# Verify decrypted text is equal to encrypted text
print("Decrypted text is the same a original m: ",str(hex(pow(c,d,n))[2:]) == "4120746f702073656372657421")
```
![[Obsidian_Management/attachments/Pasted image 20251101180522.png|750]]
## Task 3: Decrypting a message
#### Code

```python
### Task 3 start
n = int("DCBFFE3E51F62E09CE7032E2677A78946A849DC4CDDE3A4D0CB81629242FB1A5", 16)
e = int("010001", 16)
d = int("74D806F9F3A62BAE331FFE3F0A68AFE35B3D2E4794148AACBC26AA381CD7D30D", 16)
C = int("8C0F971DF2F3672B28811407E2DABBE1DA0FEBBBDFC7DCB67396567EA1E2493F", 16)
m = c = pow(C, d, n)

print(bytes.fromhex(str(hex(m)[2:])).decode("utf-8"))

# print("Decrypted Text: ", hex(m)[2:])
```

#### Output
![[Obsidian_Management/attachments/Pasted image 20251101224525.png]]

## Task 4: Signing a Message

### How a message is signed

RSA has a special symmetry:
> Encryption: $c = m^e\ \pmod{n}$
> Decryption: $m = c^d \pmod{n}$

Because of this, if you **flip** the roles:
> $s = m^d \pmod{n}$ -> Signature
> $m = s^e \pmod{n}$ -> Message verification

m could either be the original message or its hash.
That means:
- **Only the private key owner (who knows d)** can produce `s`.
- **Anyone (who knows e, n)** can verify it by checking if raising `s` to `e` gives back `m`.

This “flipped” use is what we call a **digital signature**.
```python

#################### 
# Digital Signature#
####################
n = int("DCBFFE3E51F62E09CE7032E2677A78946A849DC4CDDE3A4D0CB81629242FB1A5", 16)
e = int("010001", 16)
d = int("74D806F9F3A62BAE331FFE3F0A68AFE35B3D2E4794148AACBC26AA381CD7D30D", 16)
M = int("I owe you $2000.".encode("utf-8").hex(),16)
s = pow(M,d,n)
k = (n.bit_length() + 7) // 8
sig_hex = format(s, f"0{2*k}x")
print("signature (hex) first message:", sig_hex)
###################################################################################
n = int("DCBFFE3E51F62E09CE7032E2677A78946A849DC4CDDE3A4D0CB81629242FB1A5", 16)
e = int("010001", 16)
d = int("74D806F9F3A62BAE331FFE3F0A68AFE35B3D2E4794148AACBC26AA381CD7D30D", 16)
M = int("I owe you $3000.".encode("utf-8").hex(),16)
s = pow(M,d,n)
k = (n.bit_length() + 7) // 8
sig_hex = format(s, f"0{2*k}x")
print("signature (hex) second message:", sig_hex)
```
![[Obsidian_Management/attachments/Pasted image 20251102113712.png|750]]
### Observation
Even by changing a single number the signature is entirely different. 


## Task 5: Verifying a Signature
> $m = s^e \pmod{n}$ -> Message verification

S = 643D6F34902D9C7EC90CB0B2BCA36C47FA37165C0005CAB026C0542CBDB6802F
e = 65537
n = AE1CD4DC432798D933779FBD46C6E1247F0CF1233595113AA51B450F18116115

#### Code implementation
```python
n = int("AE1CD4DC432798D933779FBD46C6E1247F0CF1233595113AA51B450F18116115", 16)
e = int("010001", 16)
s = int("643D6F34902D9C7EC90CB0B2BCA36C47FA37165C0005CAB026C0542CBDB6802F", 16)

m_text = "Launch a missile."
m_hex = int.from_bytes(m_text.encode("utf-8"), "big")

m_signature_verification = pow(s, e, n)

print("m (hex):", format(m_hex, "x"))
print("message signature verification (hex):", format(m_signature_verification, "x"))
print("match?:", m_signature_verification == m_hex)

# recovered text 
print("recovered msg:",
      m_signature_verification.to_bytes((m_signature_verification.bit_length() + 7)//8, "big").decode("utf-8"))
```
#### Output
![[Obsidian_Management/attachments/Pasted image 20251102162958.png]]
### Corrupted signature

When I run the same code with the corrupted signature it immediately generates a completely different and longer message verification hex which fails to match. 

### output
[11/02/25]seed@VM:~/.../RSA$ python3 Task5_2.py 
m_rec (hex): 91471927c80df1e42c154fb4638ce8bc726d3d66c83a4eb6b7be0203b41ac294
match?: False
��,O�c��rm=f�:N�����place): �G'�
[11/02/25]seed@VM:~/.../RSA$ 

