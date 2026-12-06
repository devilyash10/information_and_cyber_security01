# **Diffie-Hellman Key Exchange Algorithm**

## **1. Introduction**

The **Diffie-Hellman Key Exchange Algorithm** is a cryptographic technique used by two users to establish a common secret key over an insecure communication channel.

It was developed by **Whitfield Diffie and Martin Hellman in 1976**.

The main purpose of this algorithm is to allow two parties to generate the same secret key without directly transmitting that key over the network.

**Important:** Diffie-Hellman is a key exchange algorithm, not a direct encryption algorithm. The generated secret key can be used with symmetric encryption algorithms like AES.

## **2. Working of Diffie-Hellman Algorithm**

Suppose two users, Alice and Bob, want to establish a common secret key.

[Diffie-Hellman Key Exchange via REST | by Petro Kolosov | Medium](https://images.openai.com/static-rsc-4/17xMzjhVWMIz5NO9D_udKHU9WfigyWXiKck5_VVVmo1_hfqF3w6XLsjKnIZrLks340IigCV_e7IluJenoJi9COKpIOanZFIu9JVR6T0HYFHutTeUykz8JDm4ygzIJXoj2gHuJUH1KbZX9EYWWGFTdpqaidpK19DT68v5KD2NLIE?purpose=inline)

[medium.com](https://medium.com/%40razumovsky_r/diffie-hellman-key-exchange-via-rest-b7a91c9df7b1?utm_source=chatgpt.com)

The algorithm works in the following steps:

### **Step 1: Select Public Values**

Both users agree on two public numbers:

- \\(p\\) = A large prime number.
- \\(g\\) = A generator (primitive root) modulo \\(p\\).

These values are publicly known and can be shared openly.

For our example:

\\[ p=23,\quad g=5 \\]

### **Step 2: Select Private Keys**

Both users independently choose their private keys.

- Alice selects private key \\(a=6\\).
- Bob selects private key \\(b=15\\).

These private values are kept secret and never shared.

### **Step 3: Calculate Public Keys**

Each user calculates their public key using the formula:

**Alice's Public Key:**

\\[ A=g^a\mod p \\]

\\[ A=5^6\mod23 \\]

\\[ A=15625\mod23 \\]

\\[ \boxed{A=8} \\]

**Bob's Public Key:**

\\[ B=g^b\mod p \\]

\\[ B=5^{15}\mod23 \\]

\\[ \boxed{B=19} \\]

### **Step 4: Exchange Public Keys**

- Alice sends her public key \\(A=8\\) to Bob.
- Bob sends his public key \\(B=19\\) to Alice.

These public keys can be transmitted over an insecure network.

### **Step 5: Generate Shared Secret Key**

Now both users independently calculate the shared secret key.

**Alice calculates:**

\\[ K=B^a\mod p \\]

\\[ K=19^6\mod23 \\]

\\[ \boxed{K=2} \\]

**Bob calculates:**

\\[ K=A^b\mod p \\]

\\[ K=8^{15}\mod23 \\]

\\[ \boxed{K=2} \\]

Shared Key Generated

Both Alice and Bob obtain the same secret key:

\\[ \boxed{K=2} \\]

Thus, they have successfully established a common secret key without directly exchanging it.

## **3. Important Formulas**

| Operation          | Formula           |
| ------------------ | ----------------- |
| Alice's Public Key | \\(A=g^a\mod p\\) |
| Bob's Public Key   | \\(B=g^b\mod p\\) |
| Alice's Shared Key | \\(K=B^a\mod p\\) |
| Bob's Shared Key   | \\(K=A^b\mod p\\) |

**Mathematical Principle:**

Both users get the same result because:

\\[ K=g^{ab}\mod p \\]

Alice calculates:

\\[ (g^b)^a\mod p \\]

Bob calculates:

\\[ (g^a)^b\mod p \\]

Both are mathematically equal.

## **4. Security of Diffie-Hellman**

The security of Diffie-Hellman is based on the difficulty of the **Discrete Logarithm Problem**.

An attacker may know:

- Public prime number \\(p\\).
- Generator \\(g\\).
- Alice's public key \\(A\\).
- Bob's public key \\(B\\).

However, calculating the private keys \\(a\\) and \\(b\\) from these public values is computationally difficult when secure parameters are used.

**Limitation – Man-in-the-Middle Attack:**

Basic Diffie-Hellman does not authenticate the communicating parties.

An attacker can intercept and replace public keys, establish separate shared keys with Alice and Bob, and relay their messages.

**Prevention:** Use authenticated Diffie-Hellman with digital signatures or certificates.

## **5. Advantages**

1. Allows secure key exchange over an insecure network.
2. The secret key is never transmitted directly.
3. Supports generation of a common secret key between two users.
4. Can be combined with symmetric encryption algorithms like AES.
5. Ephemeral Diffie-Hellman can provide forward secrecy.

## **6. Disadvantages**

1. Basic Diffie-Hellman does not provide authentication.
2. Vulnerable to Man-in-the-Middle attacks without authentication.
3. Requires computational resources for large mathematical operations.
4. Security depends on using sufficiently strong parameters.

## **7. Applications**

- Secure communication protocols such as TLS.
- Virtual Private Networks (VPNs).
- Secure messaging systems.
- SSH connections.
- Establishing session keys for symmetric encryption.

## **Quick Revision**

## **Diffie-Hellman at a Glance**

**1. Public values:** \\(p,g\\)

**2. Private keys:** \\(a,b\\)

**3. Public keys:**

\\[ A=g^a\mod p \\]

\\[ B=g^b\mod p \\]

**4. Shared secret:**

\\[ K=B^a\mod p=A^b\mod p \\]

**Remember:**

- Developed in 1976.
- Used for key exchange.
- Based on the Discrete Logarithm Problem.
- Basic version is vulnerable to Man-in-the-Middle attacks.

**Exam tip:** The Diffie-Hellman numerical is very important. Practise the complete calculation of public keys and the shared secret key. Also remember the difference between RSA and Diffie-Hellman: RSA supports encryption and digital signatures, whereas Diffie-Hellman is primarily used for key agreement.