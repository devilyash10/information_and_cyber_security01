# **1. IP Security (IPsec)**

## **1. Introduction**

**IP Security (IPsec)** is a set of protocols used to provide security to data transmitted over Internet Protocol (IP) networks.

It operates at the **Network Layer (Layer 3)** of the OSI model and protects IP packets through encryption, authentication and integrity checking.

IPsec is commonly used in **Virtual Private Networks (VPNs)** to establish secure communication between two networks or devices over an insecure network like the Internet.

## **2. Security Services Provided by IPsec**

IPsec provides the following security services:

1. **Confidentiality:** Encrypts data so unauthorized users cannot read it.
2. **Data Integrity:** Ensures that transmitted data has not been modified.
3. **Authentication:** Verifies the identity of the communicating parties.
4. **Anti-Replay Protection:** Prevents attackers from capturing and retransmitting old packets.
5. **Access Control:** Allows only authorized communication.

## **3. Main Protocols of IPsec**

IPsec mainly uses two protocols:

### **A. Authentication Header (AH)**

AH provides authentication and integrity protection for IP packets.

**Functions:**

- Provides data integrity.
- Provides source authentication.
- Provides anti-replay protection.
- Does not provide encryption or confidentiality.

**Important:** AH protects parts of the IP header and the payload, but mutable IP header fields are not protected.

### **B. Encapsulating Security Payload (ESP)**

ESP provides confidentiality, authentication and integrity protection.

**Functions:**

- Encrypts the data to maintain confidentiality.
- Can provide data integrity.
- Provides source authentication.
- Supports anti-replay protection.

ESP is more commonly used than AH because it provides encryption along with other security services.

### **Difference Between AH and ESP**

| AH                                             | ESP                                                    |
| ---------------------------------------------- | ------------------------------------------------------ |
| Provides authentication and integrity          | Provides confidentiality, authentication and integrity |
| Does not encrypt data                          | Encrypts data                                          |
| Protects selected IP header fields and payload | Primarily protects the payload                         |
| Protocol number 51                             | Protocol number 50                                     |

## **4. Modes of IPsec**

IPsec operates in two modes:

### **A. Transport Mode**

- In transport mode, only the IP packet's payload is protected.
- The original IP header remains unchanged and visible.
- It is generally used for communication between two individual hosts.

**Transport Mode**

![alt text](image-12.png)

### **B. Tunnel Mode**

- In tunnel mode, the entire original IP packet (header + payload) is protected.
- A new IP header is added to the packet.
- It is commonly used in VPNs to connect two different networks.

**Tunnel Mode**

![alt text](image-11.png)

### **Difference Between Transport and Tunnel Mode**

| Transport Mode                     | Tunnel Mode                            |
| ---------------------------------- | -------------------------------------- |
| Protects IP payload                | Protects the entire original IP packet |
| Original IP header remains visible | A new IP header is added               |
| Generally host-to-host             | Commonly gateway-to-gateway            |
| Less overhead                      | More overhead                          |

## **5. Applications of IPsec**

1. Site-to-site VPNs.
2. Remote access VPNs.
3. Secure communication between organizations.
4. Protection of sensitive data over public networks.

# **2. Security Association (SA)**

## **1. Definition**

A **Security Association (SA)** is a logical relationship between two communicating entities that defines how IPsec will protect the data transmitted between them.

It contains the security parameters required for secure communication, such as encryption algorithms, authentication algorithms, keys and packet lifetime.

In simple words, a Security Association defines **which security rules and keys will be used to protect IP packets**.

## **2. Important Characteristics of Security Association**

1. **Unidirectional:** An SA provides security in only one direction. For two-way communication, two separate SAs are required.
2. **Identified by Three Parameters:** Each SA is uniquely identified by:
   - Security Parameter Index (SPI).
   - Destination IP Address.
   - Security Protocol Identifier (AH or ESP).
3. **Contains Security Parameters:** It stores encryption algorithms, authentication algorithms, keys and other security information.
4. **Used by IPsec:** It defines how packets should be processed and protected.

## **3. Components of Security Association**

The important parameters of an SA include:

| Component                | Description                                          |
| ------------------------ | ---------------------------------------------------- |
| SPI                      | Identifies a particular Security Association         |
| Sequence Number Counter  | Maintains packet sequence numbers                    |
| Encryption Algorithm     | Defines the encryption method, if used               |
| Authentication Algorithm | Defines the integrity/authentication method, if used |
| Encryption Key           | Used for encrypting data                             |
| Authentication Key       | Used for authentication and integrity                |
| Lifetime                 | Defines how long the SA remains valid                |
| Mode                     | Specifies transport mode or tunnel mode              |

These parameters are stored in the **Security Association Database (SAD)**.

## **4. Working of Security Association**

1. Two communicating devices establish an SA using manual configuration or a key management protocol such as IKE (Internet Key Exchange).
2. The SA defines the security parameters for communication.
3. The sender uses the SA to protect outgoing IP packets.
4. The receiver uses the corresponding SA to verify and process incoming packets.
5. When the SA expires, a new SA may be established.

### **Diagram**

![alt text](image-10.png)

## **5. Types of Security Association**

1. **Transport Mode SA:** Protects the payload of an IP packet while retaining the original IP header.
2. **Tunnel Mode SA:** Protects the entire original IP packet by encapsulating it inside a new IP packet.

An SA can also use either AH or ESP for packet protection.

## **6. Security Association Database (SAD)**

The **Security Association Database (SAD)** stores all active Security Associations.

It contains information such as:

- SPI and destination IP address.
- Security protocol (AH or ESP).
- Encryption and authentication algorithms.
- Keys and SA lifetime.
- Sequence number and anti-replay information.

## **Difference Between IPsec and Security Association**

| IPsec                                                       | Security Association                                               |
| ----------------------------------------------------------- | ------------------------------------------------------------------ |
| A complete framework of IP security protocols.              | A logical relationship used within IPsec.                          |
| Provides encryption, authentication and integrity services. | Defines the parameters used to provide these services.             |
| Uses AH and ESP protocols.                                  | Specifies which protocol and algorithms an SA uses.                |
| Protects IP communication.                                  | Controls how a particular direction of communication is protected. |

**Quick Revision**

- **IPsec:** Secures communication at the network layer.
- **AH:** Authentication and integrity, no encryption.
- **ESP:** Encryption, and optionally authentication and integrity.
- **Transport Mode:** Protects the payload.
- **Tunnel Mode:** Protects the entire original IP packet.
- **SA:** Defines security parameters for one-way communication.
- **SPI:** Identifies a particular SA.
- **SAD:** Stores active Security Associations.
- **IKE:** Helps establish and manage Security Associations and keys.

**Exam tip:** IPsec and Security Association are closely related topics. For a 7–10 mark question, explain IPsec architecture, AH and ESP, both modes, and then explain SA with its three identifying parameters: SPI, destination IP address and security protocol.