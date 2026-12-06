# **Greatest Common Divisor (GCD)**

## **1. Definition**

The **Greatest Common Divisor (GCD)** of two or more integers is the largest positive integer that divides all the given numbers without leaving any remainder.

It is also known as the **Greatest Common Factor (GCF)** or **Highest Common Factor (HCF)**.

**Example:**

Find the GCD of 12 and 18.

Factors of 12 = 1, 2, 3, 4, 6, 12

Factors of 18 = 1, 2, 3, 6, 9, 18

Common factors = 1, 2, 3, 6

Therefore,

\\[ \boxed{GCD(12,18)=6} \\]

## **2. Methods to Find GCD**

There are two commonly used methods:

### **Method 1: Prime Factorization Method**

In this method, we express each number as a product of prime factors and multiply their common prime factors.

**Example:** Find GCD of 24 and 36.

Step 1: Prime factorization.

\\[ 24=2^3\times3 \\]

\\[ 36=2^2\times3^2 \\]

Step 2: Select common prime factors with the smallest powers.

\\[ GCD=2^2\times3^1 \\]

\\[ =4\times3 \\]

\\[ \boxed{GCD=12} \\]

### **Method 2: Euclidean Algorithm**

The Euclidean Algorithm is an efficient method to calculate GCD, especially for large numbers.

**Rule:** Divide the larger number by the smaller number and replace the larger number with the smaller number and the smaller number with the remainder. Repeat until the remainder becomes zero.

The last non-zero remainder is the GCD.

**Example:** Find GCD of 252 and 105.

Step 1:

\\[ 252=105\times2+42 \\]

Step 2:

\\[ 105=42\times2+21 \\]

Step 3:

\\[ 42=21\times2+0 \\]

Since the remainder is now zero, the last non-zero remainder is 21.

Final Answer

\\[ \boxed{GCD(252,105)=21} \\]

## **3. Properties of GCD**

1. GCD of two numbers is always a positive integer (for nonzero inputs).
2. \\(GCD(a,b)=GCD(b,a)\\) — order does not matter.
3. \\(GCD(a,0)=|a|\\).
4. If GCD of two numbers is 1, they are called **coprime numbers** or relatively prime numbers.
5. GCD of two consecutive integers is always 1.

## **4. Applications in Cryptography**

GCD plays an important role in public key cryptography, especially in the RSA algorithm.

- It is used to check whether two numbers are coprime.
- It helps determine whether a modular inverse exists.
- In RSA, the public exponent \\(e\\) must satisfy:

\\[ GCD(e,\phi(n))=1 \\]

Here, \\(\phi(n)\\) is Euler's Totient Function.

This condition ensures that the required private exponent can be calculated.

## **Quick Revision**

| Term                | Meaning                                            |
| ------------------- | -------------------------------------------------- |
| GCD                 | Largest number that divides given numbers exactly. |
| HCF                 | Another name for GCD.                              |
| Coprime numbers     | Numbers whose GCD is 1.                            |
| Euclidean Algorithm | Repeated division method to find GCD.              |
| Modular Inverse     | Exists when GCD of number and modulus is 1.        |

**Exam tip:** Learn the Euclidean Algorithm properly and practise at least 2–3 numericals. It is particularly useful in cryptography and RSA.