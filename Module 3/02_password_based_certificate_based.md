# **1. Password-Based Authentication**

## **Definition**

**Password-Based Authentication** is a security technique used to verify the identity of a user by asking them to provide a secret password along with a username or user ID.

The system compares the entered credentials with the stored authentication information. If the credentials are valid, the user is granted access.

It is one of the most common methods of authentication.

## **Working of Password-Based Authentication**

![alt text](image-2.png)

**Steps:**

1. **Registration:** The user creates an account using a username and password.
2. **Password Storage:** The server stores a securely hashed password, preferably using a password-hashing algorithm such as Argon2id or bcrypt.
3. **Login Request:** The user enters their username and password.
4. **Verification:** The server verifies the entered password against the stored password hash.
5. **Access Granted:** If the password is correct, the user is authenticated and allowed to access the system.
6. **Access Denied:** If the password is incorrect, access is rejected.

### **Example**

When a user logs into Gmail or an online banking application, they enter their email/username and password. The server verifies the credentials before granting access.

## **Types of Password-Based Authentication**

1. **Static Password:** A fixed password that remains unchanged until the user changes it.
2. **One-Time Password (OTP):** A temporary password that can generally be used only once or within a limited validity period.
3. **Passphrase:** A longer sequence of words used as a password, such as `BlueSky_River_2026`.

## **Advantages**

1. Simple and easy to implement.
2. Low implementation cost.
3. Users can access systems remotely.
4. Supported by almost all computer systems and applications.

## **Disadvantages**

1. Weak passwords can be guessed easily.
2. Vulnerable to phishing attacks.
3. Passwords may be stolen through keylogging or data breaches.
4. Users may reuse the same password across multiple websites.
5. Password management can become difficult.

## **Security Measures**

- Use long and unique passwords.
- Store passwords using secure password-hashing algorithms with salts.
- Implement account lockout or rate limiting.
- Use Multi-Factor Authentication (MFA).
- Avoid sharing passwords with others.

# **2. Certificate-Based Authentication**

## **Definition**

**Certificate-Based Authentication** is a security technique that verifies the identity of a user, device, or server using a digital certificate.

A digital certificate is an electronic document that establishes a relationship between an entity's identity and its public key.

It is generally issued and digitally signed by a trusted **Certificate Authority (CA)**.

Certificate-based authentication commonly uses **Public Key Infrastructure (PKI)**.

## **What is a Digital Certificate?**

A digital certificate contains important information such as:

1. Owner's identity (user, organization or server).
2. Owner's public key.
3. Certificate Authority's identity.
4. Certificate serial number.
5. Validity period.
6. CA's digital signature.

**Important:** The certificate contains the public key, not the owner's private key. The private key is kept securely by its owner.

## **Working of Certificate-Based Authentication**

![alt text](image-1.png)

**Steps:**

1. **Certificate Issuance:** The user or organization generates a public-private key pair and requests a certificate from a Certificate Authority (CA).
2. **Identity Verification:** The CA verifies the identity of the applicant.
3. **Certificate Generation:** The CA issues a digitally signed certificate containing the applicant's identity and public key.
4. **Certificate Presentation:** During communication, the user presents the digital certificate to the server.
5. **Certificate Verification:** The server checks the CA's digital signature, validity period, trust chain and revocation status.
6. **Proof of Private Key Ownership:** The user proves possession of the corresponding private key, usually by signing a challenge.
7. **Authentication:** If all checks succeed, the user's identity is authenticated.

### **Example**

When you visit a secure HTTPS website, your browser checks the website's digital certificate to verify its identity.

Similarly, organizations use client certificates to authenticate employees and devices before allowing access to internal networks.

## **Components of Certificate-Based Authentication**

| Component                  | Function                                                               |
| -------------------------- | ---------------------------------------------------------------------- |
| Digital Certificate        | Connects an identity with a public key.                                |
| Certificate Authority (CA) | Issues and digitally signs certificates.                               |
| Public Key                 | Used to verify digital signatures or perform cryptographic operations. |
| Private Key                | Used to prove ownership of the certificate.                            |
| PKI                        | Framework for managing digital certificates and public keys.           |

## **Advantages**

1. Provides strong authentication.
2. Reduces dependence on passwords.
3. Supports secure communication.
4. Difficult to impersonate a user without their private key.
5. Suitable for large organizations and enterprise networks.

## **Disadvantages**

1. Certificate generation and management are complex.
2. Requires a trusted Certificate Authority.
3. Certificates need renewal before expiration.
4. If the private key is stolen, an attacker may impersonate the certificate owner.
5. Revocation and certificate management require additional infrastructure.

## **Applications**

- HTTPS and SSL/TLS communication.
- Online banking and secure transactions.
- Employee authentication in organizations.
- VPN access.
- Secure email.
- Device and server authentication.

# **3. Difference Between Password-Based and Certificate-Based Authentication**

| Password-Based                                                    | Certificate-Based                                             |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| Uses username and password.                                       | Uses a digital certificate and corresponding private key.     |
| Usually relies on a password stored by the server in hashed form. | Relies on certificates issued by trusted authorities.         |
| Easier to implement.                                              | More complex to implement.                                    |
| Vulnerable to password guessing and phishing.                     | Resistant to password-guessing attacks.                       |
| Does not require a Certificate Authority.                         | Generally requires PKI and a trusted CA.                      |
| Common in websites and applications.                              | Common in enterprise networks, VPNs and secure communication. |

## **Quick Revision**

**Password-Based Authentication**

- Uses username and password.
- Server verifies the entered password.
- Example: Gmail login.
- Main risk: Password theft and guessing.

**Certificate-Based Authentication**

- Uses digital certificates and public-private key cryptography.
- Certificate is generally issued by a CA.
- Private key proves ownership of the certificate.
- Example: Client certificate authentication.
- Main risk: Private key compromise.

**Important exam point:** Remember these two differences:

- Password authentication verifies identity using something the user knows.
- Certificate authentication verifies identity using a trusted digital certificate and proof of possession of its private key.

Both are methods of authentication, but certificate-based authentication provides stronger cryptographic identity verification when properly implemented.