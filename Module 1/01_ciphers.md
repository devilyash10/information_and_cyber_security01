# **Module 1 – Substitution Ciphers, Transposition Ciphers, Block Cipher, Stream Cipher, Confusion and Diffusion**

## **1. Substitution Cipher**

### **Definition**

A substitution cipher is an encryption technique in which each character or group of characters in the plaintext is replaced by another character or group of characters to produce ciphertext.

In this technique, the **positions of characters remain the same, but their values are changed.**

### **Types of Substitution Ciphers**

**1. Caesar Cipher**

- It is one of the simplest substitution techniques.
- Each letter is shifted by a fixed number of positions in the alphabet.
- For example, with a shift of 3:

![alt text](image-3.png)

**2. Monoalphabetic Cipher**

- Each plaintext character is replaced by a fixed corresponding ciphertext character.
- The same plaintext letter always produces the same ciphertext letter.
- Example: A → Q, B → W, C → E.
- It is vulnerable to frequency analysis.

**3. Polyalphabetic Cipher**

- Uses multiple substitution alphabets instead of a single alphabet.
- The substitution changes depending on the key and position of the character.
- Example: Vigenère Cipher.
- More secure than a simple monoalphabetic cipher.

### **Advantages**

- Simple to understand and implement.
- Requires less computational effort.

### **Disadvantages**

- Simple substitution methods are vulnerable to frequency analysis.
- They do not provide strong security against modern cryptographic attacks.

## **2. Transposition Cipher**

### **Definition**

A transposition cipher is an encryption technique in which the positions of plaintext characters are rearranged according to a particular rule or key to generate ciphertext.

In this technique, **characters remain unchanged, but their positions are changed.**

### **Working**

Consider the plaintext: `HELLOWORLD`

Arrange the characters in a table and read them column-wise instead of row-wise.

![alt text](image-2.png)

### **Types of Transposition Ciphers**

1. **Rail Fence Cipher:** Plaintext characters are written diagonally in a zigzag pattern and then read row-wise.
2. **Columnar Transposition Cipher:** Plaintext is arranged in rows under columns, and columns are read according to a key.

### **Advantages**

- Characters are not changed, only their positions are rearranged.
- Can provide better security when combined with other encryption techniques.

### **Disadvantages**

- Letter frequency remains unchanged.
- Simple transposition methods can be broken using cryptanalysis.

## **3. Block Cipher**

### **Definition**

A block cipher is a symmetric encryption technique that encrypts data in fixed-size blocks using a secret key.

Each block of plaintext is converted into a corresponding block of ciphertext.

### **Working**

![alt text](image-1.png)

1. Plaintext is divided into fixed-size blocks.
2. Each block is processed using an encryption algorithm and secret key.
3. Ciphertext blocks are generated.
4. The receiver uses the corresponding decryption algorithm and key to recover the original data.

### **Examples**

- **DES:** Uses a 64-bit block size and 56-bit effective key.
- **AES:** Uses a 128-bit block size and supports 128, 192, and 256-bit keys.

### **Advantages**

- Provides strong security when properly implemented.
- Suitable for encrypting large amounts of data.
- Widely used in file and disk encryption.

### **Disadvantages**

- Requires suitable handling of data that does not fill a complete block.
- Some modes of operation require padding or additional processing.
- Incorrect use of encryption modes can reduce security.

## **4. Stream Cipher**

### **Definition**

A stream cipher is a symmetric encryption technique that encrypts plaintext one bit or one byte at a time using a continuous stream of key-generated bits called a keystream.

### **Working**

![alt text](image.png)

1. A secret key is used to generate a keystream.
2. The keystream is combined with plaintext, usually using XOR operation.
3. Ciphertext is generated and transmitted.
4. The receiver generates the same keystream using the shared key.
5. XOR operation is performed again to recover the original plaintext.

### **Example**

If:

- Plaintext = 1010
- Keystream = 1100

Using XOR:

```
  1010
⊕ 1100
------
  0110  (Ciphertext)
```

Decryption:

```
  0110
⊕ 1100
------
  1010  (Original plaintext)
```

### **Examples**

- RC4 (legacy stream cipher).
- ChaCha20 (modern stream cipher).

### **Advantages**

- Fast encryption and decryption.
- Suitable for real-time communication.
- Does not require fixed-size blocks or padding.

### **Disadvantages**

- Reusing the same keystream can seriously compromise security.
- Secure keystream generation is essential.
- Synchronization problems may occur in some stream cipher designs.
  


## **Quick Revision – Important Differences**

### **Substitution vs Transposition**

| Substitution Cipher                  | Transposition Cipher                |
| ------------------------------------ | ----------------------------------- |
| Replaces characters.                 | Rearranges characters.              |
| Character positions remain the same. | Character positions change.         |
| Letter frequencies may change.       | Letter frequencies remain the same. |
| Example: Caesar Cipher.              | Example: Rail Fence Cipher.         |

### **Block Cipher vs Stream Cipher**

| Block Cipher                | Stream Cipher                     |
| --------------------------- | --------------------------------- |
| Encrypts fixed-size blocks. | Encrypts bit/byte at a time.      |
| Processes data in blocks.   | Processes continuous data stream. |
| May require padding.        | Does not require block padding.   |
| Example: AES, DES.          | Example: ChaCha20, RC4.           |

**Important exam questions from this topic:**

1. Explain substitution and transposition ciphers with examples.
2. Differentiate between substitution and transposition techniques.
3. Explain block cipher and stream cipher with diagrams.
4. Differentiate between block cipher and stream cipher.