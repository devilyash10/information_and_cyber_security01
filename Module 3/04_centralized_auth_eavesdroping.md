## **1. Centralized Authentication**

### **Definition**

**Centralized authentication** is a security mechanism in which a central server or authority is responsible for verifying the identity of users before allowing them to access network resources.

Instead of every system maintaining its own user credentials, all authentication requests are handled by a central authentication server.

### **Working of Centralized Authentication**

1. A user tries to access a network resource or application.
2. The application forwards the user's login credentials to the central authentication server.
3. The authentication server verifies the credentials.
4. If the credentials are correct, the server sends an authentication approval.
5. The user is granted access to the requested resource.

### **Diagram**

![alt text](image-8.png)

### **Common Centralized Authentication Protocols**

- **Kerberos:** Uses tickets and a trusted third party to authenticate users securely.
- **RADIUS:** Provides centralized authentication, authorization and accounting (AAA), commonly used in networks.
- **TACACS+:** Provides centralized access control, commonly used for managing network devices.

### **Advantages**

1. **Centralized Management:** User accounts and permissions can be managed from one location.
2. **Better Security:** Security policies can be applied consistently.
3. **Easy Monitoring:** User login activities can be tracked centrally.
4. **Reduced Administration:** No need to maintain separate credentials on every system.

### **Disadvantages**

1. **Single Point of Failure:** If the authentication server fails, users may not be able to access resources.
2. **Performance Bottleneck:** A large number of requests can overload the server.
3. **Centralized Target:** If the server is compromised, many user accounts may be at risk.

**Example:** In a college or company network, students or employees use one common login system to access multiple applications.

## **2. Eavesdropping**

### **Definition**

**Eavesdropping** is a type of passive security attack in which an unauthorized person secretly listens to or monitors communication between two parties to obtain confidential information.

The attacker intercepts communication without modifying or disturbing the transmitted data.

### **Working of Eavesdropping**

1. Two parties communicate over a network.
2. An attacker secretly monitors the communication channel.
3. The attacker captures transmitted data packets.
4. The attacker analyzes the captured information to obtain sensitive data such as passwords, messages or financial details.

### **Diagram**

![alt text](image-7.png)

### **Types of Eavesdropping**

1. **Network Eavesdropping:** Monitoring network traffic to capture sensitive information.
2. **Wireless Eavesdropping:** Intercepting data transmitted over wireless networks such as unsecured Wi-Fi.
3. **Physical Eavesdropping:** Secretly listening to private conversations using recording or listening devices.

### **Effects of Eavesdropping**

- Theft of passwords and login credentials.
- Leakage of confidential messages.
- Exposure of banking and financial information.
- Loss of privacy and sensitive business information.

### **Prevention of Eavesdropping**

1. **Encryption:** Use strong encryption algorithms such as AES to protect transmitted data.
2. **Secure Protocols:** Use HTTPS, TLS and secure VPN connections.
3. **Strong Authentication:** Use multi-factor authentication to protect accounts.
4. **Secure Wi-Fi:** Use WPA2 or WPA3 encryption instead of open Wi-Fi networks.
5. **Network Security:** Use firewalls and monitor suspicious network activities.

### **Important Exam Point**

Eavesdropping is a **passive attack** because the attacker only observes or monitors communication and does not modify the data.

| Passive Attack         | Active Attack                      |
| ---------------------- | ---------------------------------- |
| Monitors communication | Modifies or disrupts communication |
| Does not alter data    | Alters, deletes or injects data    |
| Difficult to detect    | Usually easier to detect           |
| Example: Eavesdropping | Example: Message modification      |

**Remember:** Eavesdropping means *secretly listening to communication*. Centralized authentication means *verifying users through one central authority*.