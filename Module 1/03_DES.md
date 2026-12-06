# **Data Encryption Standard (DES)**

## **1. Introduction and Definition**

**Data Encryption Standard (DES)** is a symmetric key block cipher encryption algorithm used to protect digital data from unauthorized access.

It was developed by IBM and adopted as a federal encryption standard by the US government in 1977.

DES uses the **same secret key for encryption and decryption** and operates on fixed-size blocks of data.

### **Important Features of DES**

1. It is a symmetric key encryption algorithm.
2. It uses a block size of **64 bits**.
3. It has an effective key size of **56 bits** (64 bits including 8 parity bits).
4. It uses **16 rounds** of encryption.
5. It is based on the Feistel cipher structure.
6. It performs both substitution and permutation operations.

## **2. Working of DES**

DES encryption takes a 64-bit plaintext block and converts it into a 64-bit ciphertext block using a 56-bit effective key.

![alt text](image-4.png)

### **Steps involved in DES Encryption**

**Step 1: Initial Permutation (IP)**

- The 64-bit plaintext passes through an initial permutation.
- The bits are rearranged according to a fixed permutation table.
- The output is divided into two equal 32-bit halves: Left (L0) and Right (R0).

**Step 2: Division into Two Halves**

The permuted plaintext is divided into:

- Left half (L0) = 32 bits.
- Right half (R0) = 32 bits.

**Step 3: Sixteen Rounds of Processing**

DES performs 16 rounds of encryption using the Feistel structure.

In each round:

1. The right half is expanded from 32 bits to 48 bits.
2. It is XORed with a 48-bit round key.
3. The result passes through S-boxes, reducing it from 48 bits to 32 bits.
4. The output passes through a permutation (P-box).
5. It is XORed with the left half.
6. The two halves are swapped for the next round.

The round equations are:

\[ L_i = R\_{i-1} \]

\[ R_i = L\_{i-1}\oplus f(R\_{i-1},K_i) \]

Where:

- \(L_i\) = Left half of current round.
- \(R_i\) = Right half of current round.
- \(K_i\) = Round key.
- \(f\) = DES round function.
- \(\oplus\) = XOR operation.

**Step 4: Final Permutation (FP)**

- After 16 rounds, the two halves are combined.
- A final permutation is applied.
- The resulting 64-bit output is the ciphertext.

## **3. DES Key Generation**

DES uses a 64-bit key, but only 56 bits are used for encryption. The remaining 8 bits are parity bits.

The key generation process:

1. The 64-bit key passes through Permuted Choice 1 (PC-1).
2. Eight parity bits are removed, leaving 56 bits.
3. The key is divided into two 28-bit halves.
4. Both halves undergo left circular shifts in each round.
5. Permuted Choice 2 (PC-2) selects 48 bits to generate each round key.

![alt text](image-5.png)

Thus, DES generates **16 different round keys, each of 48 bits**.

## **4. DES Decryption**

- DES decryption uses the same algorithm and structure as encryption.
- The same secret key is used.
- The only difference is that the round keys are applied in reverse order, from K16 to K1.
- The original plaintext is recovered after decryption.

## **5. Advantages of DES**

1. Simple and systematic encryption structure.
2. Uses the Feistel network, making encryption and decryption convenient.
3. Historically provided strong security compared with older encryption techniques.
4. Requires relatively low computational resources.

## **6. Disadvantages of DES**

1. Its 56-bit key is too short for modern security requirements.
2. It is vulnerable to brute-force attacks.
3. Its security is insufficient against modern computing capabilities.
4. It has been replaced by stronger encryption algorithms such as AES.

## **7. Applications and Present Status**

DES was historically used in:

- Banking and financial systems.
- Electronic payment systems.
- Data communication.
- Government and business information security.

**Present status:** DES is considered insecure and is no longer recommended for protecting sensitive data. AES is widely used as its modern replacement.

## **Quick Revision**

# **DES at a glance**
![alt text](image-6.png)

**Remember for exams:** DES = 64-bit plaintext + 56-bit effective key + 16 Feistel rounds + 64-bit ciphertext.

**Most important:** Learn the DES encryption diagram, working of one round, key generation process, and advantages/disadvantages. These are particularly important for a 7–10 mark question.