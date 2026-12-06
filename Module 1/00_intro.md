# **Module 1 – Basics of Cryptography**

Let's cover these three topics in sequence with exam-oriented explanations, simple language, and moderate detail.

## **1. Basics of Cryptography**

### **Definition**

Cryptography is the technique of securing information by converting readable data (plaintext) into an unreadable form (ciphertext) so that unauthorized people cannot understand it.

It is used to maintain the confidentiality, integrity, and authenticity of information during communication.

### **Important Terminologies**

1. **Plaintext:** Original readable message or data.
2. **Ciphertext:** Encrypted, unreadable form of the original message.
3. **Encryption:** Process of converting plaintext into ciphertext.
4. **Decryption:** Process of converting ciphertext back into plaintext.
5. **Key:** A value used by an algorithm to encrypt or decrypt data.
6. **Cipher:** Mathematical algorithm used for encryption and decryption.

### **Working of Cryptography**

![alt text](image-16.png)

The process works as follows:

1. The sender prepares the original message (plaintext).
2. The encryption algorithm converts plaintext into ciphertext using a key.
3. The ciphertext is transmitted over the communication channel.
4. The receiver uses the decryption algorithm and appropriate key to recover the original message.

### **Objectives of Cryptography**

- **Confidentiality:** Only authorized users can access information.
- **Integrity:** Ensures that data is not modified during transmission.
- **Authentication:** Verifies the identity of the sender or receiver.
- **Non-repudiation:** Prevents a sender from denying that they sent a message.

### **Applications**

- Online banking and digital payments.
- Secure messaging applications.
- Password protection.
- E-commerce transactions.
- Secure internet communication (HTTPS).

## **2. Secret Key Cryptography (Symmetric Key Cryptography)**

### **Definition**

Secret Key Cryptography is an encryption technique in which the **same secret key is used for both encryption and decryption**.

Both sender and receiver must possess the same key and keep it secret.

### **Working**

![alt text](image-17.png)

1. The sender and receiver share a common secret key.
2. The sender encrypts the plaintext using the secret key.
3. The encrypted message (ciphertext) is transmitted.
4. The receiver uses the same secret key to decrypt the ciphertext.
5. The original plaintext is recovered.

### **Types of Secret Key Algorithms**

**1. Block Cipher**

- Encrypts data in fixed-size blocks.
- Each block is encrypted using the secret key.
- Example: AES and DES.

**2. Stream Cipher**

- Encrypts data one bit or byte at a time.
- Suitable for continuous data transmission.
- Example: RC4 (legacy algorithm).

### **Advantages**

1. Faster than asymmetric key cryptography.
2. Requires less computational power.
3. Suitable for encrypting large amounts of data.
4. Easy to implement in many systems.

### **Disadvantages**

1. Secure key distribution is difficult.
2. Both parties must securely maintain the secret key.
3. If the key is compromised, encrypted communication can be exposed.
4. Managing keys becomes difficult when many users communicate.

### **Applications**

- File encryption.
- Disk encryption.
- Wi-Fi security.
- Secure communication.
- Database encryption.

**Important examples:** AES (Advanced Encryption Standard) and DES (Data Encryption Standard).

## **3. Types of Attacks in Cryptography**

### **Definition**

A cryptographic attack is an attempt by an unauthorized person or attacker to obtain secret information, discover encryption keys, or modify encrypted data by exploiting weaknesses in a cryptographic system.

Attacks are broadly classified into two categories.

### **A. Passive Attacks**

In passive attacks, the attacker secretly monitors or observes communication without modifying the actual data.

**Types:**

1\. **Release of Message Contents:** The attacker reads confidential information exchanged between two parties.

2\. **Traffic Analysis:** Even if messages are encrypted, the attacker studies communication patterns, message frequency, size, and timing to obtain useful information.

**Characteristics:**

- Does not modify data.
- Difficult to detect.
- Mainly affects confidentiality.

### **B. Active Attacks**

In active attacks, the attacker modifies, deletes, inserts, or disrupts transmitted information.

**Types:**

1\. **Masquerade Attack:** An attacker pretends to be an authorized user to gain access to information.

2\. **Replay Attack:** An attacker captures a valid message and retransmits it later to perform an unauthorized action.

3\. **Modification of Messages:** An attacker changes the original message during transmission.

4\. **Denial of Service (DoS):** An attacker prevents legitimate users from accessing a service by overwhelming or disrupting the system.

**Characteristics:**

- Modifies or disrupts communication.
- Generally easier to detect than passive attacks.
- Affects integrity, authenticity, and availability.

### **Difference Between Passive and Active Attacks**

| Passive Attack               | Active Attack                                     |
| ---------------------------- | ------------------------------------------------- |
| Only monitors communication. | Modifies or disrupts communication.               |
| Does not alter data.         | Alters or interrupts data.                        |
| Difficult to detect.         | Generally easier to detect.                       |
| Affects confidentiality.     | Affects integrity, authenticity and availability. |
| Example: Traffic analysis.   | Example: Replay attack.                           |

### **Diagram: Classification of Attacks**

![alt text](image-18.png)

## **Quick Revision**

| Topic          | Remember this                          |
| -------------- | -------------------------------------- |
| Cryptography   | Securing information using encryption  |
| Plaintext      | Original readable message              |
| Ciphertext     | Encrypted message                      |
| Encryption     | Plaintext → Ciphertext                 |
| Decryption     | Ciphertext → Plaintext                 |
| Secret Key     | Same key for encryption and decryption |
| Block Cipher   | Encrypts fixed-size blocks             |
| Stream Cipher  | Encrypts bit/byte at a time            |
| Passive Attack | Only monitors information              |
| Active Attack  | Modifies or disrupts information       |

**Important for exams:** Give special attention to the working diagram of cryptography, symmetric key encryption, and the difference between passive and active attacks. These are useful topics for descriptive questions.