# **RSA Algorithm (Rivest–Shamir–Adleman)**

## **1. Introduction**

RSA is an asymmetric or public-key cryptographic algorithm used for secure communication and digital signatures.

It was developed by **Ron Rivest, Adi Shamir, and Leonard Adleman in 1977**.

RSA uses two mathematically related keys:

1. **Public Key:** Used for encryption and signature verification. It can be shared openly.
2. **Private Key:** Used for decryption and digital signing. It must be kept secret.

RSA security is based on the difficulty of factoring a very large number into its prime factors.

## **2. Working of RSA Algorithm**

RSA works in three main stages:

1. Key Generation
2. Encryption
3. Decryption

![alt text](image-1.png)

## **3. Step 1: Key Generation**

In this step, the public and private keys are generated.

**Step 1: Select two prime numbers**

Choose two prime numbers:

\[ p=3,\quad q=11 \]

**Step 2: Calculate n**

Multiply both prime numbers.

\[ n=p\times q \]

\[ n=3\times11=33 \]

**Step 3: Calculate Euler's Totient Function**

\[ \phi(n)=(p-1)(q-1) \]

\[ \phi(33)=(3-1)(11-1) \]

\[ =2\times10=20 \]

**Step 4: Choose public exponent (e)**

Choose a number \(e\) such that:

\[ 1\<e<\\phi(n) \]

And:

\[ GCD(e,\phi(n))=1 \]

Choose:

\[ e=3 \]

Because:

\[ GCD(3,20)=1 \]

**Step 5: Calculate private exponent (d)**

Find \(d\) such that:

\[ (d\times e)\mod\phi(n)=1 \]

Substitute the values:

\[ (d\times3)\mod20=1 \]

Choose:

\[ d=7 \]

Because:

\[ (7\times3)\mod20=21\mod20=1 \]

Therefore, the keys are:

- **Public Key:** \((e,n)=(3,33)\)
- **Private Key:** \((d,n)=(7,33)\)

## **4. Step 2: Encryption**

The sender encrypts the plaintext using the receiver's public key.

**Encryption Formula:**

\[ \boxed{C=M^e\mod n} \]

Where:

- \(C\) = Ciphertext
- \(M\) = Plaintext (represented as a number)
- \(e\) = Public exponent
- \(n\) = Modulus

**Example:** Suppose the plaintext is:

\[ M=4 \]

Using the public key \((3,33)\):

\[ C=4^3\mod33 \]

\[ C=64\mod33 \]

\[ \boxed{C=31} \]

Therefore, the encrypted message is 31.

## **5. Step 3: Decryption**

The receiver decrypts the ciphertext using their private key.

**Decryption Formula:**

\[ \boxed{M=C^d\mod n}\]

Where:

- \(M\) = Original plaintext
- \(C\) = Ciphertext
- \(d\) = Private exponent
- \(n\) = Modulus

Using our example:

\[ M=31^7\mod33 \]

To simplify:

\[ 31^2\mod33=4 \]

\[ 31^4\mod33=16 \]

Therefore,

\[ 31^7=31^4\times31^2\times31 \]

\[ M=(16\times4\times31)\mod33 \]

\[ M=1984\mod33 \]

\[ \boxed{M=4} \]

Thus, the original plaintext 4 is recovered successfully.

Decryption Successful

## **6. Advantages of RSA**

1. **Secure Communication:** Allows secure communication without sharing a secret key beforehand.
2. **Digital Signatures:** Supports digital signatures for authentication and integrity verification.
3. **Key Distribution:** Public keys can be shared openly.
4. **Authentication:** Helps verify the identity of the sender when used with appropriate signature protocols.

## **7. Disadvantages of RSA**

1. RSA is slower than symmetric encryption algorithms like AES.
2. It requires large key sizes for security.
3. Key generation and management are computationally expensive.
4. It is vulnerable to attacks if weak keys or improper padding are used.
5. It cannot directly encrypt large amounts of data efficiently.

## **8. Applications of RSA**

- Digital signatures.
- Secure key exchange and key transport.
- Digital certificates.
- Secure communication protocols.
- Authentication systems.

## **9. Important RSA Formulas**

| Operation         | Formula                              |
| ----------------- | ------------------------------------ |
| Calculate modulus | \\(n=p\times q\\)                    |
| Euler's Totient   | \\(\phi(n)=(p-1)(q-1)\\)             |
| Public exponent   | \\(GCD(e,\phi(n))=1\\)               |
| Private exponent  | \\(d\times e\equiv1\pmod{\phi(n)}\\) |
| Encryption        | \\(C=M^e\mod n\\)                    |
| Decryption        | \\(M=C^d\mod n\\)                    |

## **Quick Revision – RSA Algorithm**

**Key Generation**

- Select two prime numbers \\(p,q\\).
- Calculate \\(n=p\times q\\).
- Calculate \\(\phi(n)\\).
- Choose \\(e\\) such that GCD is 1.
- Calculate \\(d\\), the modular inverse of \\(e\\).

**Encryption**

\\[ C=M^e\mod n \\]

**Decryption**

\\[ M=C^d\mod n \\]

**Remember for exams:**

- RSA is an asymmetric cryptographic algorithm.
- Public key = \\((e,n)\\).
- Private key = \\((d,n)\\).
- Security depends on the difficulty of factoring large integers.
- The Extended Euclidean Algorithm helps calculate the private exponent \\(d\\).

**Important:** The numerical example uses very small prime numbers only for learning. Real RSA uses much larger keys and secure padding schemes such as OAEP for encryption and PSS for signatures.