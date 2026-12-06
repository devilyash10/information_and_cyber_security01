# **Module 5 – Web Issues**

## **9. Encrypted Tunnel**

### **1. Definition**

An **encrypted tunnel** is a secure communication path created over an untrusted network, such as the Internet. It encrypts data before transmission so that unauthorized people cannot read or modify it easily.

It is commonly used in **Virtual Private Networks (VPNs)** to provide secure communication between two networks or between a remote user and an organization.

### **2. Working of an Encrypted Tunnel**

The encrypted tunnel works through the following steps:

1. **Connection Establishment:** The sender and receiver establish a secure connection using a tunnelling protocol.
2. **Encryption:** The sender encrypts the original data before sending it.
3. **Encapsulation:** The encrypted data is placed inside another packet for transmission through the network.
4. **Transmission:** The packet travels through the Internet or another untrusted network.
5. **Decryption:** The receiver removes the outer packet and decrypts the data.
6. **Delivery:** The original data is delivered to the intended destination.

### **Diagram**

![alt text](image-7.png)

### **3. Main Features**

1. **Confidentiality:** Encryption prevents unauthorized users from reading transmitted data.
2. **Data Integrity:** Helps detect unauthorized modification of data when integrity protection is used.
3. **Authentication:** Verifies the identity of communicating parties.
4. **Secure Communication:** Protects data travelling through public networks.
5. **Encapsulation:** Carries original packets inside another packet.

### **4. Common Tunnelling Protocols**

- **IPsec:** Provides security at the network layer and is commonly used in VPNs.
- **SSL/TLS:** Provides encrypted communication and is used in secure web connections and some VPN technologies.
- **SSH:** Provides encrypted communication and can create secure tunnels.
- **OpenVPN:** Uses SSL/TLS-based technology to establish secure VPN tunnels.

### **5. Advantages**

- Protects sensitive information during transmission.
- Provides secure remote access to private networks.
- Helps prevent eavesdropping and data interception.
- Allows organizations to connect remote offices securely.

### **6. Applications**

- Remote employees accessing office networks.
- Secure communication between branch offices.
- Protecting data over public Wi-Fi.
- Secure connections between cloud networks.

**In simple words:** An encrypted tunnel works like a locked pipe through the Internet. Data passes through this pipe in encrypted form, so outsiders cannot easily understand it.

## **10. Security Architecture**

### **1. Definition**

**Security architecture** is the overall design and structure of security mechanisms, policies, technologies and procedures used to protect an organization's computer systems, networks and information.

It defines how different security components work together to provide protection against security threats and attacks.

### **2. Objectives of Security Architecture**

The main objectives are:

1. **Confidentiality:** Ensures that information is accessible only to authorized users.
2. **Integrity:** Ensures that information is not modified without authorization.
3. **Availability:** Ensures that systems and information remain available when required.
4. **Authentication:** Verifies the identity of users and systems.
5. **Authorization:** Determines what an authenticated user is allowed to access.
6. **Accountability:** Maintains records of user activities through logging and auditing.

### **3. Main Components of Security Architecture**

**1. Network Security**

Protects networks from unauthorized access and attacks using firewalls, IDS and IPS.

**2. Application Security**

Protects software and web applications from vulnerabilities such as SQL injection and cross-site scripting (XSS).

**3. Data Security**

Protects stored and transmitted data using encryption, backups and access control.

**4. Identity and Access Management (IAM)**

Manages user identities, authentication and access permissions. It includes passwords, multi-factor authentication and role-based access control.

**5. Endpoint Security**

Protects devices such as computers, laptops and mobile phones using antivirus, endpoint protection and security updates.

**6. Security Monitoring and Auditing**

Monitors system activities, detects suspicious behaviour and maintains logs for investigation.

### **4. Working of Security Architecture**

Security architecture works through multiple layers of protection:

![alt text](image-6.png)

For example, when an employee accesses an organization's website, the system first verifies their identity, checks their permissions, and then allows access to authorized resources.

### **5. Principles of Security Architecture**

1. **Least Privilege:** Users should receive only the permissions required to perform their work.
2. **Defense in Depth:** Multiple layers of security should be used instead of depending on a single security mechanism.
3. **Fail-Safe Defaults:** Access should be denied by default unless it is explicitly permitted.
4. **Separation of Duties:** Important tasks should be divided among multiple users to reduce misuse.
5. **Complete Mediation:** Every access to a protected resource should be checked.
6. **Simplicity:** Security mechanisms should be simple enough to understand, manage and maintain.

### **6. Advantages**

- Provides systematic protection to IT infrastructure.
- Reduces security risks and vulnerabilities.
- Protects sensitive information from unauthorized access.
- Helps detect and respond to security incidents.
- Improves reliability and trust in an organization's systems.
- Supports security policies and regulatory requirements.

### **Conclusion**

Security architecture provides a structured approach to protecting an organization's IT resources. It combines network security, application security, data protection, authentication, access control and monitoring to achieve confidentiality, integrity and availability.

**Remember the difference:** An encrypted tunnel is one specific security mechanism used to protect communication, whereas security architecture is the complete security design of an organization.