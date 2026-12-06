# **Euclidean Algorithm**

## **1. Definition**

The **Euclidean Algorithm** is an efficient mathematical method used to find the **Greatest Common Divisor (GCD)** or **Highest Common Factor (HCF)** of two integers.

It works by repeatedly dividing the larger number by the smaller number and replacing the numbers with the divisor and remainder until the remainder becomes zero.

**The last non-zero remainder is the GCD.**

## **2. Working Principle**

The Euclidean Algorithm is based on the following mathematical property:

\\[ GCD(a,b)=GCD(b,a\bmod b) \\]

Where:

- \\(a\\) = Larger number.
- \\(b\\) = Smaller number.
- \\(a \bmod b\\) = Remainder after division.

This process continues until the remainder becomes zero.

## **3. Step-by-Step Example**

**Question: Find the GCD of 252 and 105 using the Euclidean Algorithm.**

**Step 1:** Divide 252 by 105.

\\[ 252=105\times2+42 \\]

Remainder = 42

**Step 2:** Divide 105 by 42.

\\[ 105=42\times2+21 \\]

Remainder = 21

**Step 3:** Divide 42 by 21.

\\[ 42=21\times2+0 \\]

Remainder = 0

Since the remainder is zero, the last non-zero remainder is the GCD.

Final Answer

\\[ \boxed{GCD(252,105)=21} \\]

## **4. Algorithm / Pseudocode**

The following steps describe the Euclidean Algorithm:

1. Take two positive integers \\(a\\) and \\(b\\), where \\(a>b\\).
2. Calculate the remainder \\(r=a\bmod b\\).
3. Replace \\(a\\) with \\(b\\) and \\(b\\) with \\(r\\).
4. Repeat until \\(b=0\\).
5. The value of \\(a\\) is the GCD.

**Pseudocode:**

```
Euclidean_GCD(a, b):

    while b != 0:
        r = a % b
        a = b
        b = r

    return a
```

## **5. Applications in Cryptography**

The Euclidean Algorithm is important in cryptography, especially in public-key algorithms like RSA.

1. **RSA Key Generation:** Checks whether the public exponent \\(e\\) and Euler's totient value \\(\phi(n)\\) are coprime.

   \\[\
   GCD(e,\phi(n))=1\
   \\]
2. **Modular Inverse:** Helps calculate the modular inverse required to determine the private key in RSA.
3. **Number Theory:** Used in solving problems involving divisibility and relatively prime numbers.

## **6. Extended Euclidean Algorithm**

The **Extended Euclidean Algorithm** is an extension of the normal Euclidean Algorithm. It not only calculates the GCD but also finds two integers \\(x\\) and \\(y\\) such that:

\\[ ax+by=GCD(a,b) \\]

It is especially useful for finding the **modular multiplicative inverse** in RSA.

For example, if:

\\[ GCD(3,7)=1 \\]

Then the modular inverse of 3 modulo 7 is 5 because:

\\[ 3\times5=15\equiv1\pmod7 \\]

## **Quick Revision**

- Euclidean Algorithm finds the GCD of two integers.
- It uses repeated division.
- Formula: \\(GCD(a,b)=GCD(b,a\bmod b)\\).
- The last non-zero remainder is the GCD.
- Extended Euclidean Algorithm is used to find modular inverses.

**Exam tip:** The numerical using repeated division is the most important part to practise. Also understand the difference between the normal and Extended Euclidean Algorithms.