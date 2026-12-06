# **4. Web Security Problems**

## **1. Introduction**

**Web security problems** are vulnerabilities and threats that affect websites, web applications, web servers and users during Internet communication.

Web applications are exposed to different attacks because they handle sensitive information, accept user inputs and communicate over networks.

Attackers exploit security weaknesses to steal information, modify data, gain unauthorized access or disrupt services.

## **2. Common Web Security Problems**

### **1. Phishing Attack**

Phishing is a cyberattack in which an attacker creates fake websites, emails or messages to trick users into revealing sensitive information.

**Example:** An attacker sends a fake banking website link to steal a user's login credentials.

**Prevention:**

- Verify website URLs before entering information.
- Avoid clicking suspicious links.
- Use multi-factor authentication.

### **2. SQL Injection**

SQL Injection is an attack in which an attacker inserts malicious SQL statements into application input fields to manipulate or access a database.

**Example:** An attacker manipulates a login form to bypass authentication or retrieve unauthorized database information.

**Prevention:**

- Use parameterized queries.
- Validate user inputs.
- Apply proper database access controls.

### **3. Cross-Site Scripting (XSS)**

Cross-Site Scripting is an attack in which an attacker injects malicious scripts into a web page that are executed in another user's browser.

**Example:** An attacker injects a malicious JavaScript script into a comment section of a website.

**Prevention:**

- Validate and sanitize user input.
- Apply proper output encoding.
- Use Content Security Policy (CSP).

### **4. Session Hijacking**

Session hijacking is an attack in which an attacker steals or misuses a user's active session identifier to gain unauthorized access to their account.

**Example:** An attacker steals a session cookie and uses it to access another user's account.

**Prevention:**

- Use HTTPS.
- Set Secure and HttpOnly cookie attributes.
- Regenerate session IDs after login.
- Set appropriate session expiry times.

### **5. Denial of Service (DoS) Attack**

A Denial of Service attack attempts to make a website or server unavailable by overwhelming it with excessive requests or traffic.

**Example:** An attacker sends a large number of requests to a website, making it slow or unavailable to legitimate users.

**Prevention:**

- Use firewalls and traffic filtering.
- Apply rate limiting.
- Use DDoS protection services.

### **6. Man-in-the-Middle (MITM) Attack**

A Man-in-the-Middle attack occurs when an attacker secretly intercepts communication between two parties and may read or modify the transmitted information.

**Example:** An attacker intercepts communication between a user and a website through an insecure network.

**Prevention:**

- Use HTTPS with TLS.
- Verify digital certificates.
- Avoid unsecured public Wi-Fi for sensitive transactions.

### **7. Malware Attack**

Malware is malicious software designed to damage systems, steal information or gain unauthorized access.

Examples include viruses, worms, Trojans, ransomware and spyware.

**Prevention:**

- Install updated antivirus software.
- Avoid downloading files from untrusted sources.
- Regularly update operating systems and applications.

### **8. Password Attacks**

Password attacks involve attempts to obtain user passwords through guessing, brute force, credential theft or dictionary attacks.

**Prevention:**

- Use strong and unique passwords.
- Enable multi-factor authentication.
- Apply login attempt limits.
- Store passwords using secure hashing algorithms.

## **3. Summary of Common Web Security Problems**

| Attack            | Main Purpose                                     |
| ----------------- | ------------------------------------------------ |
| Phishing          | Stealing sensitive information through deception |
| SQL Injection     | Manipulating databases                           |
| XSS               | Executing malicious scripts in browsers          |
| Session Hijacking | Taking over user sessions                        |
| DoS               | Making services unavailable                      |
| MITM              | Intercepting communication                       |
| Malware           | Damaging systems or stealing data                |
| Password Attack   | Obtaining user passwords                         |

## **4. General Measures to Improve Web Security**

1. **Encryption:** Use HTTPS and TLS to protect communication.
2. **Authentication:** Use strong passwords and multi-factor authentication.
3. **Input Validation:** Validate user input to prevent injection attacks.
4. **Access Control:** Give users only the permissions they require.
5. **Firewall:** Filter unauthorized network traffic.
6. **Regular Updates:** Keep software and security patches up to date.
7. **Security Testing:** Perform vulnerability assessments and penetration testing.
8. **Backup:** Maintain regular backups to recover from security incidents.

## **5. Conclusion**

Web security problems can affect the confidentiality, integrity and availability of web applications and user information. Attacks such as phishing, SQL injection, XSS, session hijacking and DoS can be prevented or reduced through proper encryption, authentication, input validation, access control and regular security testing.

## **Quick Revision – Module 5**

**Web Security Problems**

- Phishing → Fake websites and messages.
- SQL Injection → Database manipulation.
- XSS → Malicious scripts in browsers.
- Session Hijacking → Stealing session IDs.
- DoS → Making websites unavailable.
- MITM → Intercepting communication.
- Malware → Malicious software.
- Password Attacks → Stealing or guessing passwords.

**Exam tip:** Cookies can be asked as a 5-mark question. Web security problems can be asked as a 7–10 mark question, so prepare the definition, working/example and prevention of each major attack.