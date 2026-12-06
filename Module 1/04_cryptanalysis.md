# **Cryptanalysis**

## **1. Definition**

Cryptanalysis is the process of analyzing and breaking a cryptographic system to recover the original plaintext or secret key without having authorized access to the key.

It is used to identify weaknesses in encryption algorithms and understand how attackers can break encrypted messages.

**In simple words:** Cryptanalysis means trying to break encryption without knowing the secret key.

## **2. Objectives of Cryptanalysis**

1. **Recover Plaintext:** Obtain the original message from encrypted data.
2. **Discover Secret Key:** Find the key used for encryption.
3. **Identify Weaknesses:** Find security flaws in cryptographic algorithms.
4. **Analyze Security:** Evaluate the strength of an encryption technique.

## **3. Types of Cryptanalytic Attacks**

Cryptanalytic attacks are classified based on the information available to the attacker.

### **1. Ciphertext-Only Attack (COA)**

- The attacker has access only to encrypted messages (ciphertext).
- The attacker tries to recover the original plaintext or secret key.
- It is generally difficult because the attacker has limited information.

**Example:** An attacker intercepts an encrypted message and tries to understand its contents.

### **2. Known-Plaintext Attack (KPA)**

- The attacker has access to both plaintext and its corresponding ciphertext.
- The attacker analyzes their relationship to discover the encryption key or decrypt other messages.

**Example:** An attacker knows a particular original message and its encrypted version and uses them to analyze the cipher.

### **3. Chosen-Plaintext Attack (CPA)**

- The attacker can choose specific plaintext messages and obtain their corresponding ciphertext.
- The attacker studies the encryption results to identify weaknesses or discover information about the key.

**Example:** An attacker submits selected messages to an encryption system and observes their encrypted outputs.

### **4. Chosen-Ciphertext Attack (CCA)**

- The attacker can choose ciphertexts and obtain their corresponding decrypted plaintexts.
- The attacker analyzes the results to find weaknesses in the encryption system.

**Example:** An attacker submits selected encrypted messages to a decryption service and studies the returned plaintext.

## **4. Other Common Cryptanalytic Techniques**

**1. Brute Force Attack**

- The attacker tries all possible keys until the correct key is found.
- It becomes difficult when the key size is large.

**2. Frequency Analysis**

- It studies how frequently letters or symbols appear in ciphertext.
- Commonly used to break simple substitution ciphers.
- For example, in English, the letter 'E' appears frequently.

**3. Differential Cryptanalysis**

- It studies how differences in plaintext affect differences in ciphertext.
- It is mainly used to analyze block cipher algorithms.

**4. Linear Cryptanalysis**

\- It uses mathematical relationships between plaintext, ciphertext, and key bits to find information about the secret key.

## **5. Difference Between Cryptography and Cryptanalysis**

| Cryptography                               | Cryptanalysis                                |
| ------------------------------------------ | -------------------------------------------- |
| Protects information using encryption.     | Attempts to break encryption.                |
| Focuses on data security.                  | Focuses on finding weaknesses.               |
| Creates secure cryptographic systems.      | Analyzes existing cryptographic systems.     |
| Uses encryption and decryption algorithms. | Uses mathematical and analytical techniques. |

## **6. Importance of Cryptanalysis**

1. Helps identify weaknesses in encryption algorithms.
2. Improves the security of cryptographic systems.
3. Helps develop stronger encryption techniques.
4. Protects sensitive information from attackers.
5. Helps evaluate the strength of cryptographic algorithms.

## **Quick Revision**

**Four important attack models**

| Attack | Information available                   |
| ------ | --------------------------------------- |
| COA    | Only ciphertext                         |
| KPA    | Plaintext + ciphertext                  |
| CPA    | Chosen plaintext + ciphertext           |
| CCA    | Chosen ciphertext + decrypted plaintext |

**Memory trick:**

- COA → Ciphertext Only
- KPA → Known Plaintext
- CPA → Choose Plaintext
- CCA → Choose Ciphertext

**Important for exams:** Learn the definition, four main types of cryptanalytic attacks, and the difference between cryptography and cryptanalysis. These are useful for 5–10 mark questions.