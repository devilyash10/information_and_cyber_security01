# **Module 3 – Authentication**

## **Topic 1: One-Way Authentication**

### **1. Introduction**

**Authentication** is the process of verifying the identity of a user, sender, or communicating party before allowing access to information or services.

**One-Way Authentication** is an authentication technique in which only one party verifies the identity of the other party.

In simple words, one person proves their identity to another person, but the other person does not need to prove their identity in return.

**Example:** When a user logs into a website using a username and password, the website verifies the user's identity. The user does not necessarily verify the identity of the website through this login process.

### **2. Working of One-Way Authentication**

Suppose Alice wants to send a message to Bob and prove that the message is genuinely from her.

![alt text](image.png)

**Steps:**

1. Alice prepares a message for Bob.
2. Alice generates an authentication value using a secret key or digital signature.
3. Alice sends the message along with the authentication information to Bob.
4. Bob receives the message and verifies the authentication information.
5. If verification succeeds, Bob accepts Alice's identity as authenticated.

Thus, only Bob verifies Alice's identity. Alice does not authenticate Bob in return.

### **3. Methods of One-Way Authentication**

One-way authentication can be implemented using different techniques.

**1. Password-Based Authentication**

- The user provides a username and password.
- The server checks the credentials.
- If they match, the user is authenticated.

Example: Logging into an email account.

**2. Message Authentication Code (MAC)**

- A MAC is generated using a secret key and message.
- The receiver uses the shared secret key to verify the MAC.
- It helps ensure message integrity and authenticity.

\[ MAC=HMAC(K,M) \]

Here, \(K\) is the secret key and \(M\) is the message.

**3. Digital Signature**

- The sender signs the message using their private key.
- The receiver verifies the signature using the sender's public key.
- It provides authentication and integrity.

**4. Challenge-Response Authentication**

- The receiver sends a random challenge to the sender.
- The sender generates a response using a secret key.
- The receiver verifies the response.
- If the response is correct, the sender is authenticated.

### **4. Advantages**

1. Simple to implement and use.
2. Requires less communication than mutual authentication.
3. Useful when only one party needs to verify the identity of another.
4. Can be implemented using passwords, MACs and digital signatures.

### **5. Disadvantages**

1. Only one party is authenticated.
2. It does not verify the identity of the other communicating party.
3. Password-based systems may be vulnerable to phishing and password theft.
4. Without proper protection, replay attacks may occur.

### **6. Applications**

- User login systems.
- Email authentication.
- Online banking login.
- Client authentication to a server.
- Secure message transmission.

### **7. Difference Between One-Way and Two-Way Authentication**

| One-Way Authentication                   | Two-Way Authentication                                            |
| ---------------------------------------- | ----------------------------------------------------------------- |
| Only one party verifies the other.       | Both parties verify each other.                                   |
| Authentication happens in one direction. | Authentication happens in both directions.                        |
| Simpler communication process.           | Requires authentication from both sides.                          |
| Example: Client login to a server.       | Example: Mutual authentication in secure communication protocols. |

## **Quick Revision**

**One-Way Authentication**

- Only one party verifies the identity of another party.
- Used to establish the authenticity of a sender or user.
- Methods: Password, MAC, Digital Signature and Challenge-Response.
- Example: User logging into a website.
- Main limitation: The other party's identity is not automatically verified.

**Remember:** One-Way = One party proves its identity; Two-Way = Both parties prove their identities.

**Exam tip:** For a 5–7 mark answer, prepare the definition, working diagram, authentication methods, advantages, disadvantages and difference between one-way and two-way authentication.