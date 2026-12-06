# **1. Hash Function**

## **Definition**

A **Hash Function** is a mathematical function that converts input data of any size into a fixed-size output called a **Hash Value**, Hash Code, or Message Digest.

It is widely used in cryptography to ensure data integrity and detect unauthorized modifications.

**In simple words:** A hash function takes any message as input and produces a fixed-length unique-looking value as output.

![alt text](image-3.png)

### **Example**

Suppose we apply a hash function to two different messages:

- Input 1: HELLO
- Input 2: HELLO WORLD

Both messages will produce hash values of the same fixed length when using the same hash algorithm.

For example, SHA-256 always produces a **256-bit hash value**, regardless of the input size.

## **Characteristics of a Cryptographic Hash Function**

1. **Fixed Output Size:** It produces a fixed-length hash value regardless of input size.
2. **Deterministic:** The same input always produces the same hash value.
3. **One-Way Function:** It should be computationally infeasible to recover the original input from its hash.
4. **Avalanche Effect:** A small change in input should produce a significantly different hash value.
5. **Collision Resistance:** It should be computationally difficult to find two different inputs that produce the same hash value.
6. **Fast Computation:** It should efficiently generate hash values.

## **Types of Hash Algorithms**

| Algorithm | Hash Size | Status                               |
| --------- | --------- | ------------------------------------ |
| MD5       | 128 bits  | Insecure                             |
| SHA-1     | 160 bits  | Insecure                             |
| SHA-256   | 256 bits  | Secure for general cryptographic use |
| SHA-512   | 512 bits  | Secure for general cryptographic use |

MD5 and SHA-1 are no longer considered secure against collision attacks.

## **Applications of Hash Functions**

1. **Password Storage:** Stores password hashes instead of plain-text passwords. In practice, password-specific algorithms such as Argon2id, bcrypt or scrypt are preferred.
2. **Data Integrity:** Detects whether data has been modified.
3. **Digital Signatures:** Hashes are used as part of digital signature processes.
4. **File Verification:** Checks whether downloaded files have been altered.
5. **Blockchain:** Hash functions help connect and verify blocks of transactions.

# **2. Attack on Collision Resistance**

## **Definition**

A **Collision Attack** is a cryptographic attack in which an attacker tries to find two different input messages that produce the same hash value.

Mathematically:

\[ H(M_1)=H(M_2) \]

Where:

- \(H\) = Hash function.
- \(M_1\) and \(M_2\) = Two different messages.
- Both messages produce the same hash value.

This situation is called a **Hash Collision**.

## **How Collision Attack Works**

![alt text](image-2.png)

**Steps:**

1. The attacker selects two different messages.
2. Both messages are passed through the same hash function.
3. The attacker tries different inputs until both produce the same hash value.
4. Once a matching hash is found, a collision has been achieved.
5. The attacker may exploit the collision in systems that incorrectly rely on hash equality as proof of message integrity or authenticity.

### **Example**

Suppose a hash function produces the following output:

\[ H(\text{"MESSAGE A"})=12345 \]

\[ H(\text{"MESSAGE B"})=12345 \]

Although the two messages are different, their hash values are identical.

This is called a collision.

## **Types of Collision-Related Attacks**

**1. Birthday Attack**

- It uses the birthday paradox to find two different inputs with the same hash value.
- It requires approximately \(2^{n/2}\) operations for an ideal \(n\)-bit hash function.
- It is commonly used to explain why hash length matters.

**2. Chosen-Prefix Collision Attack**

- The attacker chooses two different message prefixes.
- The attacker constructs suitable suffixes so that both complete messages produce the same hash value.
- It can be dangerous for poorly designed digital signature systems.

**3. Identical-Prefix Collision Attack**

- Two messages start with the same prefix.
- Different suffixes are created to produce the same hash value.
- It exploits weaknesses in certain hash algorithms.

## **Effects of Collision Attacks**

1. **Data Integrity Issues:** An attacker may create different data with the same hash value.
2. **Digital Signature Forgery:** Weak collision-resistant hash functions may allow an attacker to exploit signature systems.
3. **File Verification Problems:** Different files may appear to have matching hash values.
4. **Security Weakness:** It reduces trust in systems that depend on collision resistance.

## **Prevention of Collision Attacks**

1. Use modern cryptographic hash functions such as SHA-256 or SHA-512.
2. Avoid outdated algorithms such as MD5 and SHA-1.
3. Use sufficiently long hash outputs.
4. Use secure digital signature schemes and proper message authentication.
5. Keep cryptographic libraries updated.

## **3. Important Properties of Hash Functions**

Cryptographic hash functions are expected to provide three important security properties:

| Property                   | Meaning                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------- |
| Preimage Resistance        | Given a hash, it should be difficult to find the original input.                      |
| Second Preimage Resistance | Given one input, it should be difficult to find a different input with the same hash. |
| Collision Resistance       | It should be difficult to find any two different inputs with the same hash.           |

**Understand the difference:**

- Preimage: Find a message from its hash.
- Second preimage: Given one message, find another message with the same hash.
- Collision: Find any two different messages with the same hash.

## **Quick Revision**

**Hash Function**

- Converts input of any size into a fixed-size hash.
- Used for integrity verification.
- Examples: SHA-256 and SHA-512.

**Collision Attack**

- Finds two different inputs with the same hash.
- Formula: \\(H(M_1)=H(M_2)\\).
- Birthday attack is an important collision-finding technique.

**Three Security Properties**

1. Preimage Resistance
2. Second Preimage Resistance
3. Collision Resistance

**Exam tip:** The three security properties of hash functions and the birthday attack are particularly important. Learn their definitions and differences carefully.