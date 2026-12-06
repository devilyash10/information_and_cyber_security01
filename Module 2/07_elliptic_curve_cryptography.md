
# **Topic 8 – Elliptic Curve Cryptography (ECC)**

## **1. Introduction**

**Elliptic Curve Cryptography (ECC)** is a public-key cryptographic technique based on the mathematical properties of elliptic curves over finite fields.

It provides strong security using comparatively smaller key sizes than traditional algorithms such as RSA.

ECC uses two mathematically related keys:

1. **Public Key:** Shared openly with others.
2. **Private Key:** Kept secret by the owner.

ECC is widely used in secure communication, digital signatures, key exchange and mobile devices.

**Main idea:** ECC achieves strong cryptographic security with smaller keys and less computational and storage requirements.

## **2. Elliptic Curve Equation**

ECC is based on the following mathematical equation:

\[ \boxed{y^2=x^3+ax+b} \]

Where:

- \(x,y\) = Coordinates of a point on the curve.
- \(a,b\) = Constants that define the curve.

For cryptography, elliptic curves are generally defined over finite fields. A commonly used form is:

\[ \boxed{y^2\equiv x^3+ax+b\pmod p} \]

Where \(p\) is a prime number.

The curve must satisfy the condition:

\[ 4a^3+27b^2\not\equiv0\pmod p \]

This ensures that the curve is non-singular.

![alt text](image-5.png)


**Important:** ECC performs mathematical operations on points lying on the elliptic curve. These points are used to generate public and private keys.

## **3. Basic Mathematical Operations in ECC**

ECC mainly uses three mathematical operations.

### **A. Point Addition**

Point addition means adding two points on an elliptic curve to obtain another point on the same curve.

Suppose two points are:

\[ P=(x_1,y_1) \]

\[ Q=(x_2,y_2) \]

Their addition produces another point:

\[ R=P+Q \]

For distinct points, the slope is:

\[ \lambda=\frac{y_2-y_1}{x_2-x_1} \]

The resulting coordinates are:

\[ x_3=\lambda^2-x_1-x_2 \]

\[ y_3=\lambda(x_1-x_3)-y_1 \]

In finite-field ECC, division is performed using a modular multiplicative inverse.

### **B. Point Doubling**

Point doubling means adding a point to itself.

\[ R=P+P=2P \]

The slope is calculated as:

\[ \lambda=\frac{3x_1^2+a}{2y_1} \]

The resulting coordinates are:

\[ x_3=\lambda^2-2x_1 \]

\[ y_3=\lambda(x_1-x_3)-y_1 \]

These operations are performed modulo the prime number \(p\) in prime-field ECC.

### **C. Scalar Multiplication**

Scalar multiplication means adding a point repeatedly.

For example:

\[ Q=kP \]

It means adding point \(P\) to itself \(k\) times.

\[ Q=P+P+P+\cdots+P \]

This is the most important operation in ECC because it is used for key generation.

**Security principle:** Given \(P\) and \(Q=kP\), finding the value of \(k\) is computationally difficult when secure curve parameters are used. This is called the **Elliptic Curve Discrete Logarithm Problem (ECDLP)**.

## **4. Working of Elliptic Curve Cryptography**

ECC uses public and private keys for secure communication.

![alt text](image-4.png)

### **Step 1: Select Elliptic Curve Parameters**

The communicating parties agree on public parameters:

- Elliptic curve equation.
- Finite field.
- Generator point \(G\).
- Order of the generator point \(n\).

### **Step 2: Generate Private Key**

The user selects a random integer \(d\) as the private key.

\[ 1\leq d\leq n-1 \]

The private key must be kept secret.

### **Step 3: Generate Public Key**

The public key is calculated by multiplying the generator point with the private key.

\[ \boxed{Q=dG} \]

Where:

- \(Q\) = Public key.
- \(d\) = Private key.
- \(G\) = Public generator point.

The public key can be shared openly, but the private key is never shared.

### **Step 4: Secure Communication**

The generated keys are used in ECC-based cryptographic schemes such as:

- ECDH for key exchange.
- ECDSA for digital signatures.
- ECIES for public-key encryption.

## **5. Important Algorithms Based on ECC**

ECC is not a single encryption algorithm. It is a family of cryptographic techniques based on elliptic curve mathematics.

### **A. Elliptic Curve Diffie-Hellman (ECDH)**

ECDH is a key exchange algorithm based on elliptic curves.

It allows two users to generate a common secret key without directly transmitting the secret key.

**Working:**

1\. Alice selects private key \(a\) and calculates public key:

\[ A=aG\]

2\. Bob selects private key \(b\) and calculates public key:

\[ B=bG \]

3\. They exchange their public keys.

4\. Alice calculates the shared secret:

\[ S=aB \]

5\. Bob calculates the shared secret:

\[ S=bA \]

Both obtain the same result:

\[ \boxed{S=abG} \]

Thus, both users generate the same shared secret.

**Application:** Secure key exchange in communication protocols.

### **B. Elliptic Curve Digital Signature Algorithm (ECDSA)**

ECDSA is a digital signature algorithm based on elliptic curve cryptography.

It is used to generate and verify digital signatures.

**Working:**

1. The sender generates a private key and corresponding public key.
2. A hash of the message is calculated.
3. The sender uses the private key and a unique random value to generate a digital signature.
4. The message and signature are sent to the receiver.
5. The receiver uses the sender's public key to verify the signature.

**Applications:**

- Digital certificates.
- Secure transactions.
- Software authentication.
- Blockchain systems.

## **6. Advantages of ECC**

1. **Smaller Key Size:** ECC provides strong security with smaller keys compared to RSA.
2. **High Performance:** Requires less computational power for comparable security levels.
3. **Less Storage:** Smaller keys and signatures reduce storage requirements.
4. **Lower Bandwidth:** Smaller cryptographic data requires less network bandwidth.
5. **Suitable for Mobile Devices:** Useful in smartphones, IoT devices and embedded systems.
6. **Strong Security:** Based on the mathematical difficulty of the elliptic curve discrete logarithm problem.

## **7. Disadvantages of ECC**

1. **Complex Mathematics:** Its mathematical concepts and implementation are difficult.
2. **Implementation Errors:** Incorrect implementation can create serious security weaknesses.
3. **Parameter Selection:** Secure curve parameters must be selected carefully.
4. **Compatibility:** Some older systems may not support ECC.
5. **Side-Channel Attacks:** Improper implementations may leak private key information through timing or power consumption.

## **8. Applications of ECC**

- SSL/TLS and HTTPS communication.
- Secure messaging applications.
- Digital signatures.
- Cryptocurrency and blockchain.
- Internet of Things (IoT).
- Mobile banking and financial transactions.
- Secure key exchange.

## **9. Difference Between RSA and ECC**

| RSA                                                      | ECC                                                                                                    |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Based on integer factorization difficulty.               | Based on elliptic curve discrete logarithm difficulty.                                                 |
| Uses public and private keys.                            | Uses public and private keys.                                                                          |
| Requires larger key sizes.                               | Requires smaller key sizes for comparable security.                                                    |
| Comparatively higher storage and bandwidth requirements. | Lower storage and bandwidth requirements.                                                              |
| Commonly used for encryption and digital signatures.     | Commonly used for key exchange and digital signatures; encryption schemes can also be built using ECC. |
| Example: RSA-2048.                                       | Example: P-256.                                                                                        |

### **Approximate Security Comparison**

| ECC Key Size | RSA Key Size | Approximate Security |
| ------------ | ------------ | -------------------- |
| 224 bits     | 2048 bits    | 112 bits             |
| 256 bits     | 3072 bits    | 128 bits             |
| 384 bits     | 7680 bits    | 192 bits             |
| 521 bits     | 15360 bits   | 256 bits             |

This table shows why ECC is preferred in many applications where smaller key sizes are important.

## **10. Quick Revision – ECC**

## **Elliptic Curve Cryptography**

**Definition:** Public-key cryptography based on elliptic curve mathematics.

**Main equation:**

\[ y^2=x^3+ax+b \]

**Key generation:**

\[ Q=dG \]

**Important mathematical operations:**

1. Point Addition
2. Point Doubling
3. Scalar Multiplication

**Important ECC algorithms:**

- ECDH – Key Exchange.
- ECDSA – Digital Signature.
- ECIES – Public-Key Encryption.

**Security is based on:** Elliptic Curve Discrete Logarithm Problem (ECDLP).

## **Important Exam Questions – Topic 7 and 8**

Prepare these questions for revision:

1. Explain Digital Signature Standard (DSS) with a neat diagram.
2. Explain the Digital Signature Algorithm (DSA), including signature generation and verification.
3. What is a digital signature? Explain its advantages and applications.
4. Explain Elliptic Curve Cryptography (ECC) with its mathematical equation.
5. Explain point addition, point doubling and scalar multiplication in ECC.
6. Explain the working of ECDH and ECDSA.
7. Compare RSA and ECC.
8. Explain the advantages, disadvantages and applications of ECC.

**Exam preparation tip:** For DSS, focus on signature generation and verification. For ECC, focus on the curve equation, mathematical operations, key generation, ECDH and ECDSA. These are the core concepts of both topics.

*Note for syllabus accuracy:* The DSA explanation above covers the traditional DSS commonly taught in cryptography courses. Modern NIST DSS standards have evolved, so DSA's current approval status for generating new signatures differs from older textbook descriptions.