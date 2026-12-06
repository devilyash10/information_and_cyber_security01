# **Topic 7 – Digital Signature Standard (DSS)**

## **1. Introduction**

The **Digital Signature Standard (DSS)** is a cryptographic standard used to create and verify digital signatures. It provides a way to verify the identity of the sender and ensure that a message has not been modified during transmission.

DSS was developed by the **National Institute of Standards and Technology (NIST)**.

The original DSS was published in 1994 and used the **Digital Signature Algorithm (DSA)**.

A digital signature is the electronic equivalent of a handwritten signature, but it provides additional security through cryptographic techniques.

**Main purpose of DSS:**

- Authentication – verifies the identity of the sender.
- Integrity – ensures that the message has not been changed.
- Non-repudiation – provides evidence that the message was signed using the signer's private key.

**Important:** Digital signatures do not provide confidentiality. Encryption is required if the message must remain secret.

## **2. Working of Digital Signature**

A digital signature works using two keys:

1. **Private Key:** Used by the sender to generate the digital signature.
2. **Public Key:** Used by the receiver to verify the digital signature.

![alt text](image-6.png)

The process is divided into two main stages.

### **A. Digital Signature Generation**

Suppose Alice wants to send a digitally signed message to Bob.

**Step 1: Message Creation**

Alice creates a message that she wants to send to Bob.

**Step 2: Hash Generation**

A hash function is applied to the message to generate a fixed-size message digest.

\[ h=H(M) \]

Where:

- \(M\) = Original message.
- \(H\) = Hash function.
- \(h\) = Message digest.

**Step 3: Signature Generation**

Alice uses her private key and the message digest to generate a digital signature.

\[ S=Sign\_{PrivateKey}(h) \]

**Step 4: Transmission**

Alice sends both the original message and its digital signature to Bob.

### **B. Digital Signature Verification**

**Step 1: Receive Message**

Bob receives the original message and its digital signature.

**Step 2: Generate Hash**

Bob independently calculates the hash of the received message.

\[ h_1=H(M) \]

**Step 3: Verify Signature**

Bob uses Alice's public key to verify the digital signature and obtains or validates the signed message digest.

**Step 4: Compare Hash Values**

Bob checks whether the calculated hash matches the digest authenticated by the signature.

- If both match, the signature is valid and the message has not been modified.
- If they do not match, verification fails.

## **3. Digital Signature Algorithm (DSA)**

DSA is the algorithm traditionally associated with the original Digital Signature Standard.

It is based on the mathematical difficulty of the **Discrete Logarithm Problem**.

DSA uses a public-private key pair to generate and verify digital signatures.

### **A. Key Generation**

The signer generates a public and private key.

The main parameters are:

- \(p\): A large prime number.
- \(q\): A prime factor of \(p-1\).
- \(g\): A generator.
- \(x\): Private key.
- \(y\): Public key.

The public key is calculated as:

\[ y=g^x\mod p \]

Here, \(x\) is kept secret, while \(y\) is shared publicly.

### **B. Signature Generation**

To generate a signature, the signer performs the following steps:

1. Calculate the hash of the message.
2. Select a random secret number \(k\), which must be unique and unpredictable for each signature.
3. Calculate \(r\) and \(s\).

The formulas are:

\[ r=(g^k\mod p)\mod q \]

\[ s=k^{-1}(H(M)+xr)\mod q \]

The digital signature consists of two values:

\[ \boxed{(r,s)} \]

**Important:** Reusing or exposing the random value \(k\) can reveal the private key.

### **C. Signature Verification**

The receiver uses the sender's public key to verify the signature.

The verification calculations are:

\[ w=s^{-1}\mod q \]

\[ u_1=H(M)w\mod q \]

\[ u_2=rw\mod q \]

\[ v=((g^{u_1}y^{u_2}\mod p)\mod q) \]

The signature is valid if:

\[ \boxed{v=r} \]

This confirms that the signature is mathematically valid for the received message and public key.

## **4. Advantages of Digital Signature Standard**

1. **Authentication:** Confirms the identity of the signer when the public key is properly authenticated.
2. **Integrity:** Detects unauthorized modifications to messages.
3. **Non-repudiation:** Provides evidence of signing, subject to proper key control and legal requirements.
4. **Security:** Uses cryptographic algorithms to protect digital transactions.
5. **Efficiency:** Allows electronic documents to be signed and verified without physical signatures.

## **5. Disadvantages of DSS**

1. It requires proper public and private key management.
2. Digital signatures do not encrypt the message.
3. If the private key is compromised, an attacker may create fraudulent signatures.
4. Signature generation and verification require computational resources.
5. A secure hash function and reliable public-key authentication are necessary.

## **6. Applications of Digital Signatures**

- Online banking and financial transactions.
- Electronic contracts and agreements.
- Government documents and e-governance.
- Software and application verification.
- Digital certificates.
- Secure email communication.

## **7. Difference Between Digital Signature and Encryption**

| Digital Signature                            | Encryption                                                                |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| Provides authentication and integrity.       | Provides confidentiality.                                                 |
| Sender signs using their private key.        | Sender encrypts using the receiver's public key in public-key encryption. |
| Receiver verifies using sender's public key. | Receiver decrypts using their private key.                                |
| Helps provide non-repudiation.               | Does not automatically provide non-repudiation.                           |

## **Quick Revision – DSS**

- DSS stands for Digital Signature Standard.
- Original DSS was published by NIST in 1994.
- Original DSS used DSA.
- DSA is based on the Discrete Logarithm Problem.
- Private key is used for signing.
- Public key is used for verification.
- Provides authentication, integrity and non-repudiation.
- Does not provide confidentiality.
- 
## **Important Exam Questions – Topic 6 and 7**

Prepare these questions for revision:

1. Explain Digital Signature Standard (DSS) with a neat diagram.
2. Explain the Digital Signature Algorithm (DSA), including signature generation and verification.
3. What is a digital signature? Explain its advantages and applications.


*Note for syllabus accuracy:* The DSA explanation above covers the traditional DSS commonly taught in cryptography courses. Modern NIST DSS standards have evolved, so DSA's current approval status for generating new signatures differs from older textbook descriptions.