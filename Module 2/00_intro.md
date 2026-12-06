# **Module 2 – Public Key Cryptography and Modulo Arithmetic**

We will cover these topics one by one in syllabus order, using simple explanations and exam-oriented examples.

## **1. Public Key Cryptography**

### **Definition**

Public Key Cryptography is also known as **Asymmetric Cryptography**. It is a cryptographic technique that uses two different but mathematically related keys:

1. **Public Key:** Shared openly with everyone. It is used for encryption or signature verification.
2. **Private Key:** Kept secret by the owner. It is used for decryption or digital signing.

Unlike symmetric cryptography, it does not use the same key for encryption and decryption.

### **Working of Public Key Cryptography**

Suppose Alice wants to send a confidential message to Bob.

![alt text](image.png)

**Steps:**

1. Bob generates a pair of keys: public key and private key.
2. Bob shares his public key with Alice.
3. Alice encrypts the message using Bob's public key.
4. The encrypted message is sent to Bob.
5. Bob decrypts the message using his private key.
6. Bob receives the original message.

**Important:** A message encrypted with Bob's public key can be decrypted using the corresponding private key.

### **Examples of Public Key Algorithms**

- **RSA:** Used for encryption and digital signatures.
- **ECC (Elliptic Curve Cryptography):** Provides strong security with smaller key sizes.
- **Diffie-Hellman:** Used for securely establishing a shared secret key.
- **ElGamal:** An asymmetric encryption algorithm.

### **Advantages**

1. **Key Distribution:** Public keys can be shared openly, making key distribution easier.
2. **Digital Signatures:** Supports authentication and verification of messages.
3. **Scalability:** Users do not need a separate shared secret key with every other user.
4. **Security:** Private keys remain secret and are not shared during communication.

### **Disadvantages**

1. It is slower than symmetric key cryptography.
2. Requires more computational power.
3. Public keys need authentication to prevent impersonation attacks.
4. Key generation and management can be complex.

### **Applications**

- Secure communication over the internet.
- Digital signatures and certificates.
- SSL/TLS and HTTPS.
- Secure key exchange.
- Online banking and e-commerce.

### **Difference Between Symmetric and Asymmetric Cryptography**

| Symmetric Cryptography                      | Asymmetric Cryptography               |
| ------------------------------------------- | ------------------------------------- |
| Uses a single shared key.                   | Uses a pair of keys.                  |
| Encryption and decryption use the same key. | Uses related public and private keys. |
| Faster.                                     | Comparatively slower.                 |
| Key distribution is difficult.              | Public key can be shared openly.      |
| Example: AES, DES.                          | Example: RSA, ECC.                    |

**Remember:** Symmetric = One key; Asymmetric = Two keys.

## **2. Modulo Arithmetic**

### **Definition**

Modulo arithmetic is a mathematical operation that finds the **remainder** when one integer is divided by another integer.

It is represented by the symbol **mod**.

For example:

\[ 17 \mod 5 = 2 \]

Because when 17 is divided by 5, the remainder is 2.

### **General Formula**

\[ a \mod n = r \]

Where:

- \(a\) = Number being divided.
- \(n\) = Divisor or modulus.
- \(r\) = Remainder.

### **Examples**

| Operation       | Calculation       | Answer |
| --------------- | ----------------- | ------ |
| \(10 \mod 3\) | 10 ÷ 3, remainder | 1      |
| \(15 \mod 4\) | 15 ÷ 4, remainder | 3      |
| \(20 \mod 5\) | 20 ÷ 5, remainder | 0      |
| \(23 \mod 7\) | 23 ÷ 7, remainder | 2      |
| \(29 \mod 6\) | 29 ÷ 6, remainder | 5      |

### **Properties of Modulo Arithmetic**

**1. Addition**

\[ (a+b)\mod n \]

Example:

\[ (7+5)\mod 4=12\mod 4=0 \]

**2. Subtraction**

\[ (a-b)\mod n \]

Example:

\[ (9-4)\mod 5=5\mod 5=0 \]

**3. Multiplication**

\[ (a\times b)\mod n \]

Example:

\[ (4\times 6)\mod 5=24\mod 5=4 \]

**4. Exponentiation**

\[ a^b\mod n \]

Example:

\[ 2^3\mod 5=8\mod 5=3 \]

### **Modular Arithmetic in Cryptography**

Modulo arithmetic plays an important role in cryptographic algorithms such as RSA, Diffie-Hellman and other public-key systems.

For example, RSA uses modular exponentiation:

\[ C=M^e\mod n \]

Where:

- \(M\) = Plaintext message.
- \(e\) = Public exponent.
- \(n\) = Modulus.
- \(C\) = Encrypted message.

It helps perform mathematical operations within a defined range of numbers.

### **Important Terms**

**1. Congruence**

Two numbers are congruent modulo \(n\) if they leave the same remainder when divided by \(n\).

It is represented as:

\[ a\equiv b\pmod n \]

Example:

\[ 17\equiv 5\pmod {12} \]

Both leave remainder 5 when divided by 12.

**2. Modular Inverse**

The modular inverse of \(a\) modulo \(n\) is a number \(x\) such that:

\[ (a\times x)\mod n=1 \]

Example: Find the modular inverse of 3 modulo 7.

\[ (3\times 5)\mod 7=15\mod 7=1 \]

Therefore, the modular inverse is **5**.

A modular inverse exists only when \(a\) and \(n\) are coprime (their GCD is 1).

## **Quick Revision**

| Topic                   | Key Point                            |
| ----------------------- | ------------------------------------ |
| Public Key Cryptography | Uses public and private keys.        |
| Public Key              | Shared openly.                       |
| Private Key             | Kept secret.                         |
| Modulo Arithmetic       | Finds the remainder after division.  |
| Congruence              | Two numbers have the same remainder. |
| Modular Inverse         | Product gives remainder 1.           |

**Important for exams:** Practice modulo addition, subtraction, multiplication, exponentiation, and modular inverse numericals. These concepts are especially useful when studying RSA and Diffie-Hellman.