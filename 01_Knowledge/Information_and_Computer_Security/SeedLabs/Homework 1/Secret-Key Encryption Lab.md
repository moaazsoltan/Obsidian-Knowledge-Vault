---
tags:
aliases: ddbe83d2-3825-4080-b043-6f123f55209a
created: 2025-10-30 10:38:27
modified: 2026-02-22 16:31:45
visit-later: true
parent:
---
# Secret-Key Encryption Lab

## Task 2
Task 2 introduced me to encrypting files using different cipher types.  Namely aes-128-cbc, aes-128-cfb and bf-cbc. To encrypt files with the aforementioned cipher types the openssl program is used with various parameters including the key, initialisation vector, input, output and cipher type.

### My first attempt
![[Obsidian_Management/attachments/Pasted image 20251030105622.png|750]]
During my first attempt I learnt that that aes-128 requires an IV that is at least 32 characters long. This is automatically rectified by adding trialing zeros to my IV,  which means the actual value used for the IV is **01020304050607080000000000000000** instead of my initial input of **0102030405060708**. This makes the IV input size 128 bits as every hexadecimal is 4 bits. So if I were to use aes-256-cbc I would require a 64 character key. 

### Second Attempt
![[Obsidian_Management/attachments/Pasted image 20251030110424.png|750]]
```bash
[10/30/25]seed@VM:~/Desktop$ openssl enc -aes-128-cbc -e -in plaintext -out cipher.bin -K 70724101945566778889aabbccddeeff -iv 01020304050607080000000000000000 -P
salt=2013000000000000
key=70724101945566778889AABBCCDDEEFF
iv =01020304050607080000000000000000
```
During my second attempt I realised that the block size regardless of the AES variation is 128-bits. The IV is always the same size as the block size. Meaning, regardless of the AES variation we are using the IV will always be 128 bits. However it is the key size that varies according to the aes variation. The 256 variation would require a key size of 256 which is 64 hex charters.
### Attempting aes-256-cbc encryption and decryption
![[Obsidian_Management/attachments/Pasted image 20251030112120.png|750]]
```bash
[10/30/25]seed@VM:~/Desktop$ openssl enc -aes-256-cbc -e -in plaintext -out cipher256.bin -K 70724101945566778889aabbccddeeff70724101945566778889aabbccddeeff -iv 01020304050607080000000000000000
[10/30/25]seed@VM:~/Desktop$ openssl enc -aes-256-cbc -d -in cipher256.bin -out p256 -K 70724101945566778889aabbccddeeff70724101945566778889aabbccddeeff -iv 01020304050607080000000000000000
[10/30/25]seed@VM:~/Desktop$ 
```

## Task 3
### ECB
![[Obsidian_Management/attachments/Pasted image 20251030114708.png|750]]
ECB doesn't use IV as it uses the same key for every 128 bits block. While CBC uses an IV input. 

### Encrypting picture file
#### ECB
```bash
[10/30/25]seed@VM:~/Desktop$ openssl enc -aes-128-ecb -e -in pic_original.bmp -out cipher_pic_ecb -K 70724101945566778889AABBCCDDEEFF -Psalt=2013000000000000
key=70724101945566778889AABBCCDDEEFF
[10/30/25]seed@VM:~/Desktop$ 
```

![[Obsidian_Management/attachments/Pasted image 20251030115759.png|750]]
#### CBC
```bash
[10/30/25]seed@VM:~/Desktop$ openssl enc -aes-128-cbc -e -in pic_original.bmp -out cipher_pic_cbc -K 70724101945566778889AABBCCDDEEFF -iv 70724101901020304050607080f0FAAE -P
salt=2013000000000000
key=70724101945566778889AABBCCDDEEFF
iv =70724101901020304050607080F0FAAE
[10/30/25]seed@VM:~/Desktop$ 
```

![[Obsidian_Management/attachments/Pasted image 20251030120207.png|750]]
#### header and body
![[Obsidian_Management/attachments/Pasted image 20251030121324.png|750]]
#### First attempt at reconstruction
During my first attempt reconstruction was incorrect  and inaccurate because I was also encrypting the header.

#### Second attempt
During my second attempt the output was still corrupted. I combined the encrypted header with the ecb-encrypted body but that didn't produce anything similar to the original image. I realised that beacuse of the salted

![[Obsidian_Management/attachments/Pasted image 20251030153212.png|500]]![[Obsidian_Management/attachments/Pasted image 20251030164318.png|500]]
![[Obsidian_Management/attachments/Pasted image 20251030164246.png|750]]
#### Additional observations
The padding is causing issues when reconstructing the image using the encrypted header and the encrypted body. Basically the image is corrupted when I attempt to recombined the original header with the encrypted body of the image
![[Obsidian_Management/attachments/Pasted image 20251030132236.png|750]]
## Task 4: Padding
Padding shows up as **extra bytes** in block modes (ECB/CBC), while stream-like modes (CFB/OFB) don’t pad at all. I used the size to decide whether padding has taken place or not

![[Obsidian_Management/attachments/Pasted image 20251030160616.png|750]]
```bash
[10/30/25]seed@VM:~/.../Task 4$ openssl enc -aes-128-ecb -e -in plaintext -out P_ecb.bin -K 00112233445566778889aabbccddeeff -p
salt=2013000000000000
key=00112233445566778889AABBCCDDEEFF
[10/30/25]seed@VM:~/.../Task 4$ openssl enc -aes-128-cbc -e -in plaintext -out P_cbc.bin -K 00112233445566778889aabbccddeeff -iv 01020304050607080102030405060708
[10/30/25]seed@VM:~/.../Task 4$ openssl enc -aes-128-cfb -e -in plaintext -out P_cfb.bin -K 00112233445566778889aabbccddeeff -iv 01020304050607080102030405060708
[10/30/25]seed@VM:~/.../Task 4$ openssl enc -aes-128-ofb -e -in plaintext -out P_ofb.bin -K 00112233445566778889aabbccddeeff -iv 01020304050607080102030405060708
[10/30/25]seed@VM:~/.../Task 4$ ls -l
total 20
-rw-rw-r-- 1 seed seed 64 Oct 30 09:05 P_cbc.bin
-rw-rw-r-- 1 seed seed 49 Oct 30 09:05 P_cfb.bin
-rw-rw-r-- 1 seed seed 64 Oct 30 09:05 P_ecb.bin
-rw-rw-r-- 1 seed seed 49 Oct 30 08:43 plaintext
-rw-rw-r-- 1 seed seed 49 Oct 30 09:05 P_ofb.bin
[10/30/25]seed@VM:~/.../Task 4$ 
```

The clearly shows that padding happens in **cbc** and **ecb** but not in ofb.

Additional Confirmation using hexdump

![[Obsidian_Management/attachments/Pasted image 20251030161245.png|750]]

## Task 5: Error Propagation - Corrupt Cipher Text
### Prediction
Almost all the information aside from the corrupted byte and the succeeding one for the modes that involve chaining (cbc). Where as modes that do not chaining we will only lose the single corrupted block or possibly byte.  Since I'm using AES a single block is 128 bits which is 16 bytes -> 16 charterers. Therefore For chain modes I'll likely corrupt at least 2 blocks which would add up to 32 characters overall. For other modes I'll likely only corrupt a single block. 

After manually corrupting one of the bytes it caused that specific byte in additional to a few adjacent bytes after it to be completely corrupted. However, after that the remaining bytes were completely decrypted correctly without any problems.

### Actual results
#### Original Text
![[Obsidian_Management/attachments/Pasted image 20251031140418.png|750]]
#### Using Blesshex editor to corrupt 55th byte
![[Obsidian_Management/attachments/Pasted image 20251031140619.png]]
![[Obsidian_Management/attachments/Pasted image 20251031150425.png|750]]
#### CBC post corruption and decryption
![[Obsidian_Management/attachments/Pasted image 20251031150509.png]]
#### CFB post corruption and decryption
![[Obsidian_Management/attachments/Pasted image 20251031150522.png]]

#### ECB post corruption and decryption
![[Obsidian_Management/attachments/Pasted image 20251031150554.png]]

#### OFB post corruption and decryption
![[Obsidian_Management/attachments/Pasted image 20251031150614.png]]
### Conclusion
After carrying out different decryption modes, corrupting the 55th byte and the subsequent decryption of the file I can see that the files were impacted differently based on the decryption mode.

For **CBC** the language entirely changed which was unexpected. I only expected a 2 128 bits block corruption. I have carried this exercise a couple of times to verify that's how cbc should be impacted.
For CFB, just over a full block was corrupted, more than 16 characters.
For **ECB** exactly a single block was corrupted which is 16 characters.
As for **OFB** only the single corrupted bit was corrupted

## Task 6: Initial Vector (IV) and Common Mistakes
> Generating a random IV using Linux terminal: openssl rand -hex 16

**IV I will use**
V1: bff4dc7d2ec580ce4d97a6f58fead8e2
V2: 09bec28ceb55416c8f523f067d2f4d3b

My first observation is what when I use the same IV and key I get the exact same ciphertext. Whereas if I use the same key but different IV I obtain a completely different ciphertext.

![[Obsidian_Management/attachments/Pasted image 20251031204920.png|750]]