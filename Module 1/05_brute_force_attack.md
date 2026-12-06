# **Brute Force Attack**

## **1. Definition**

A Brute Force Attack is a cryptographic attack in which an attacker tries **all possible combinations of keys or passwords** until the correct one is found.

It does not require advanced mathematical knowledge of the encryption algorithm. Instead, it relies on repeatedly testing possible keys.

**In simple words:** The attacker keeps guessing different keys until the correct key unlocks the encrypted information.

## **2. Working of Brute Force Attack**

![alt text](image-13.png)

The attack works as follows:

1. The attacker obtains encrypted data.
2. The attacker identifies the possible key length or key space.
3. Different possible keys are generated.
4. Each key is tested to decrypt the ciphertext.
5. The results are checked for meaningful plaintext.
6. When the correct key is found, the original message is recovered.

## **3. Example**

Suppose an encryption system uses a 3-digit numeric key.

The possible keys range from 000 to 999.

The attacker tries:

- 000 → Incorrect key.
- 001 → Incorrect key.
- 002 → Incorrect key.
- ...
- 527 → Correct key.

Thus, the attacker may need to test up to 1000 possible combinations to find the correct key.

## **4. Types of Brute Force Attacks**

1. **Simple Brute Force Attack:** Tries every possible combination until the correct password or key is found.
2. **Dictionary Attack:** Uses a list of commonly used passwords or words instead of trying every possible combination.
3. **Hybrid Attack:** Combines dictionary words with numbers, symbols, or other variations.
4. **Reverse Brute Force Attack:** Uses one commonly known password against many different accounts.

## **5. Advantages and Disadvantages**

**Advantages:**

- Simple attack method.
- Does not require detailed knowledge of the encryption algorithm.
- Can eventually find the correct key if enough time and resources are available.

**Disadvantages:**

- Requires significant time and computational power.
- Becomes impractical with longer and stronger keys.
- May trigger account lockouts and security monitoring.

## **6. Prevention of Brute Force Attacks**

1. Use long and complex passwords.
2. Use sufficiently large encryption key sizes.
3. Implement account lockout or rate limiting.
4. Enable Multi-Factor Authentication (MFA).
5. Use CAPTCHA to prevent automated attempts.
6. Monitor repeated failed login attempts.

## **7. Brute Force Attack on DES**

- DES uses an effective key size of 56 bits.
- Therefore, it has \(2^{56}\) possible keys.
- An attacker can theoretically try every possible key.
- Modern computing capabilities make this key size insufficient for strong security.

\[ 2^{56}=72,057,594,037,927,936 \]

This is why DES is considered insecure today and has been replaced by stronger algorithms such as AES.

## **Quick Revision**

| Point                   | Answer                          |
| ----------------------- | ------------------------------- |
| Attack type             | Cryptanalytic attack            |
| Main technique          | Trying all possible keys        |
| Requirement             | Computational power and time    |
| Main weakness exploited | Weak or short keys              |
| Prevention              | Strong keys, MFA, rate limiting |
| DES key size            | 56 bits                         |

**Important exam point:** Brute force attack is based on exhaustive key search. Its success depends mainly on the key space and available computational resources.