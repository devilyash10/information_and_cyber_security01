# **Firewalls: Functionality, Policies and Access Control**

## **1. Introduction to Firewall**

A **Firewall** is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts as a protective barrier between a trusted internal network and an untrusted network, such as the Internet.

The main purpose of a firewall is to prevent unauthorized access while allowing legitimate communication.

**Example:** When a computer connected to a company network accesses the Internet, the firewall checks the network traffic and decides whether to allow or block it.

## **2. Functionality of Firewall**

A firewall performs several important security functions:

### **1. Packet Filtering**

- Examines incoming and outgoing data packets.
- Checks information such as source IP address, destination IP address, port number and protocol.
- Allows or blocks packets according to predefined rules.

### **2. Access Control**

- Controls which users and devices can access particular network resources.
- Prevents unauthorized users from accessing protected systems.

### **3. Traffic Monitoring**

- Monitors network traffic entering and leaving the network.
- Identifies suspicious communication and unusual activities.

### **4. Network Address Translation (NAT)**

- Allows multiple devices in a private network to share a public IP address.
- Helps hide internal IP addresses from external networks.

### **5. Application Filtering**

- Controls network traffic based on applications or services.
- For example, an organization can block access to certain applications or websites.

### **6. Logging and Reporting**

- Maintains records of network activities.
- Helps administrators identify security incidents and investigate suspicious traffic.

### **7. Protection Against Attacks**

\- Helps protect networks against unauthorized access, malicious traffic and certain types of network attacks.

## **3. Firewall Policies**

### **Definition**

A **Firewall Policy** is a set of predefined rules that determines which network traffic should be allowed, blocked or monitored.

Firewall policies help administrators control network communication according to an organization's security requirements.

### **Types of Firewall Policies**

**1. Allow Policy**

- Permits specific network traffic.
- Allows communication that is considered safe and authorized.

Example: Allowing employees to access an official company website.

**2. Deny Policy**

- Blocks specific network traffic.
- Prevents unauthorized or unwanted communication.

Example: Blocking access to malicious websites.

**3. Default Deny Policy**

- Blocks all network traffic unless it is explicitly permitted by a rule.
- Provides strong security because only approved communication is allowed.

**4. Default Allow Policy**

- Allows network traffic unless it is explicitly blocked by a rule.
- Requires careful configuration because unwanted traffic may be permitted.

### **Principles of Firewall Policy**

1. **Least Privilege:** Allow only the network access necessary for users and applications.
2. **Default Deny:** Block all traffic that is not explicitly permitted.
3. **Rule Ordering:** Firewall rules should be arranged properly because rule order can affect traffic decisions.
4. **Regular Review:** Firewall rules should be reviewed and updated regularly.
5. **Logging:** Important network activities should be recorded for security monitoring.

## **4. Access Control in Firewall**

### **Definition**

**Access Control** is a security mechanism that determines who can access a network, system or resource and what actions they are allowed to perform.

In firewalls, access control is implemented through rules that allow or deny network communication based on defined conditions.

### **Methods of Access Control**

**1. IP Address-Based Access Control**

- Allows or blocks traffic based on source and destination IP addresses.
- Example: Allowing access only from authorized office IP addresses.

**2. Port-Based Access Control**

- Controls communication based on port numbers.
- Example:
  - Port 80 – HTTP
  - Port 443 – HTTPS
  - Port 22 – SSH

**3. Protocol-Based Access Control**

\- Allows or blocks traffic based on network protocols such as TCP, UDP and ICMP.

**4. User-Based Access Control**

- Controls network access based on user identity or credentials.
- Example: Allowing only authorized employees to access company resources.

**5. Application-Based Access Control**

- Allows or blocks specific applications.
- Example: Blocking unauthorized file-sharing applications.

## **5. Working of a Firewall**

A firewall examines network traffic and compares it with configured security rules.

The basic working process is:

1. A user or device sends a request to access a network resource.
2. The firewall receives and examines the network traffic.
3. It checks the source address, destination address, port, protocol and other relevant information.
4. It compares the traffic with predefined firewall policies.
5. If the traffic satisfies the rules, it is allowed; otherwise, it is blocked.
6. The firewall may record the activity in its logs.

### **Firewall Working Diagram**

![alt text](image-3.png)

## **6. Advantages of Firewall**

1. **Network Protection:** Protects internal networks from unauthorized access.
2. **Traffic Control:** Controls incoming and outgoing network communication.
3. **Access Management:** Allows administrators to define network access rules.
4. **Attack Prevention:** Helps prevent certain network-based attacks.
5. **Monitoring:** Maintains logs of network activities.
6. **Privacy:** Helps protect internal network information from external exposure.

## **7. Limitations of Firewall**

1. A firewall cannot completely protect against all cyberattacks.
2. Incorrect firewall configuration may create security vulnerabilities.
3. It cannot fully prevent attacks caused by malicious insiders.
4. It may not detect malware hidden inside permitted encrypted traffic unless additional inspection is configured.
5. Advanced firewalls can be expensive and require skilled administrators.

## **8. Types of Firewalls**

| Type                            | Description                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| Packet Filtering Firewall       | Filters packets using IP addresses, ports and protocols.                               |
| Stateful Inspection Firewall    | Tracks active connections and checks packets against connection state.                 |
| Application-Level Gateway       | Inspects application-layer traffic.                                                    |
| Circuit-Level Gateway           | Checks session establishment and connection information.                               |
| Next-Generation Firewall (NGFW) | Provides advanced inspection, application awareness and intrusion prevention features. |

## **9. Conclusion**

A firewall is an essential network security mechanism that protects systems from unauthorized access and unwanted network traffic. Its functionality, firewall policies and access control mechanisms help organizations maintain secure and controlled network communication.

**Quick Revision – Important Exam Points**

- **Firewall:** Protects a network by monitoring and filtering traffic.
- **Functionality:** Packet filtering, monitoring, NAT, application filtering and logging.
- **Firewall Policy:** Rules that decide whether traffic is allowed or blocked.
- **Default Deny:** Block everything unless explicitly permitted.
- **Access Control:** Determines who can access network resources.
- **Access Control Methods:** IP-based, port-based, protocol-based, user-based and application-based.
- **Types:** Packet filtering, stateful inspection, application gateway and NGFW.

**Exam tip:** For a 7–10 mark question, explain the definition, functionality, firewall policies, access control methods and working diagram.