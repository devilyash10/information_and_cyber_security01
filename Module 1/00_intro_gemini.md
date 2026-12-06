**Module 1: Basics of Cryptography**, **Secret Key Cryptography**, and **Types of Attacks**.

---

### 1. Basics of Cryptography

#### Definition

* **Cryptography** is the technique of securing information by converting readable data (**plaintext**) into an unreadable form (**ciphertext**) so unauthorized parties cannot understand it.


* It protects information during storage and transmission by supporting **confidentiality**, **integrity**, **authentication**, and **non-repudiation**.



#### Important Terminologies

1. **Plaintext:** Original, readable message or data before encryption.


2. **Ciphertext:** Scrambled, unreadable output produced after encryption.


3. **Encryption:** Process of converting **plaintext** into **ciphertext** using a cipher and a key.


4. **Decryption:** Reverse process of converting **ciphertext** back into **plaintext**.


5. **Key:** Secret or public value used by an algorithm to encrypt or decrypt data.


6. **Cipher:** Mathematical algorithm or rule that performs encryption and decryption.



#### Working of Cryptography

1. The sender prepares the original **plaintext** message.


2. The **encryption algorithm** transforms the plaintext into **ciphertext** using a **key**.


3. The **ciphertext** travels across a communication channel.


4. The receiver applies the **decryption algorithm** and appropriate **key** to recover the original **plaintext**.



```text
  [Plaintext] --+
                v
           +---------+
  [Key] ---> |Encrypt| ---> [Ciphertext] ===(Channel)===> [Ciphertext] --+
           +---------+                                                    v
                                                                     +---------+
                                                            [Key] -> |Decrypt| -> [Plaintext]
                                                                     +---------+

```

*What to draw in the exam:* Draw two boxes (**Encrypt** and **Decrypt**) linked across a **Channel** carrying **Ciphertext**, with **Plaintext** entering Encrypt, **Plaintext** leaving Decrypt, and a **Key** arrow feeding into the process.

#### Objectives and Applications

* **Confidentiality:** Ensures only authorized users can read the information.


* **Integrity:** Ensures data has not been altered or tampered with during transmission.


* **Authentication:** Verifies the identity of the communicating sender or receiver.


* **Non-repudiation:** Prevents a sender from falsely denying that they sent a message.


* **Applications:** Used in online banking, digital payments, secure messaging, password protection, e-commerce, and HTTPS.



---

### 2. Secret Key Cryptography (Symmetric Key Cryptography)

#### Definition

* **Secret key cryptography** (symmetric key cryptography) is an encryption method where the **same secret key** is used for both encryption and decryption.


* Both the sender and the receiver must hold the same key and keep it secret from unauthorized users.



#### Working

1. The sender and receiver share a common **secret key** beforehand.


2. The sender encrypts the **plaintext** into **ciphertext** using the secret key.


3. The **ciphertext** is transmitted over the network.


4. The receiver decrypts the **ciphertext** using the **same secret key**.


5. The original **plaintext** is restored at the receiver's end.



#### Types of Secret Key Algorithms

* **Block Cipher:** Encrypts data in fixed-size blocks (for example, 64-bit or 128-bit blocks) using the secret key; common examples are **DES** and **AES**.


* **Stream Cipher:** Encrypts data one bit or byte at a time, making it well suited for continuous data streams; a classic example is **RC4**.



#### Advantages, Disadvantages, and Applications

* **Advantages:** Faster than asymmetric cryptography, requires lower computational power, works well for large volumes of data, and is straightforward to implement.


* **Disadvantages:** Secure key distribution is difficult, both parties must keep the key safe, a leaked key exposes messages, and key management grows harder as the number of users increases.


* **Applications:** Used for file encryption, full-disk encryption, Wi-Fi security, database encryption, and secure data channels using **AES** and **DES**.



> **Hinglish Quick Note:** *Symmetric encryption mein lock aur key ek hi hoti hai—ye fast hoti hai, bas key ko safe tareeke se share aur store karna dhyan se karna padta hai.*

---

### 3. Types of Attacks in Cryptography

#### Definition

* A **cryptographic attack** is an unauthorized attempt to expose secret data, recover keys, or tamper with communication by exploiting weaknesses in a cryptographic system.


* Attacks are broadly grouped into **passive attacks** and **active attacks**, alongside specific analytical and brute-force methods.



#### A. Passive Attacks

* In a **passive attack**, the attacker secretly observes or monitors communication without altering the data being sent.


* **Release of Message Contents:** The attacker reads sensitive message data directly when traffic is unprotected.


* **Traffic Analysis:** Even when data is encrypted, the attacker studies communication patterns, message size, frequency, and timing to gather useful intelligence.


* **Characteristics:** Does not modify data, is difficult to detect, and primarily threatens **confidentiality**.



#### B. Active Attacks

* In an **active attack**, the attacker modifies, injects, replays, deletes, or disrupts transmitted data or system availability.


* **Masquerade Attack:** An attacker pretends to be another authorized user or entity to gain unauthorized access.


* **Replay Attack:** An attacker captures a valid data transmission and resends it later to repeat an action without authorization.


* **Modification of Messages:** An attacker alters part of a message in transit or delays/reorders packets to change their meaning.


* **Denial of Service (DoS):** An attacker floods or disrupts a system or network so legitimate users cannot access the service.


* **Characteristics:** Alters or interrupts communication, is generally easier to detect than passive attacks, and threatens **integrity**, **authenticity**, and **availability**.



#### Passive vs. Active Attacks

| Feature | Passive Attack | Active Attack |
| --- | --- | --- |
| **Nature of Action** | Only monitors or observes communication

 | Modifies, replays, alters, or disrupts communication

 |
| **Data Modification** | Does not alter data

 | Alters or interrupts data

 |
| **Detectability** | Difficult to detect

 | Generally easier to detect

 |
| **Security Goal Affected** | Mainly **confidentiality**

 | **Integrity**, **authenticity**, and **availability**

 |
| **Examples** | Release of message contents, traffic analysis

 | Masquerade, replay, message modification, DoS

 |

#### Additional Attack Classifications (Cipher / Key Access)

* **Ciphertext-Only Attack:** Attacker has only **ciphertext** and uses frequency/statistical analysis to deduce plaintext or the key.
* **Known-Plaintext Attack:** Attacker knows some **plaintext–ciphertext** pairs and uses them to find the key or cipher pattern.
* **Chosen-Plaintext Attack:** Attacker picks specific **plaintext** inputs and obtains their **ciphertext** to deduce key information.
* **Chosen-Ciphertext Attack:** Attacker chooses **ciphertext** blocks and observes decrypted outputs to infer the key or decrypt target data.
* **Brute-Force Attack:** Attacker tries **every possible key** in the key space ($2^k$ keys for a $k$-bit key) until valid plaintext is found.
* **Cryptanalysis:** Attacker uses mathematical or structural weaknesses in the cipher algorithm to break it more efficiently than brute force.

> **Memory Trick:** **P**assive = **P**eeking only (confidentiality); **A**ctive = **A**ltering/attacking flow (integrity, authenticity, availability).
> 
> 

---

### Quick Revision

| Topic | Remember This |
| --- | --- |
| **Cryptography** | Securing data by converting plaintext into ciphertext

 |
| **Plaintext** | Original readable message

 |
| **Ciphertext** | Scrambled, unreadable encrypted message

 |
| **Encryption** | Converts plaintext $\rightarrow$ ciphertext

 |
| **Decryption** | Converts ciphertext $\rightarrow$ plaintext

 |
| **Secret Key** | Same key used for both encryption and decryption

 |
| **Block Cipher** | Encrypts fixed-size blocks (e.g., DES, AES)

 |
| **Stream Cipher** | Encrypts bit or byte at a time (e.g., RC4)

 |
| **Passive Attack** | Observes/monitors traffic without altering data

 |
| **Active Attack** | Modifies, replays, or disrupts communication

 |

---
