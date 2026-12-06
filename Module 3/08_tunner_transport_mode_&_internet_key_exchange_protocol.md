# **1. Transport Mode and Tunnel Mode in IPsec**

IPsec supports two modes of operation: **Transport Mode** and **Tunnel Mode**. These modes define how IP packets are protected during transmission.

## **A. Transport Mode**

### **Definition**

Transport Mode is an IPsec mode in which only the **payload (data portion)** of the original IP packet is protected, while the original IP header remains unchanged.

### **Working**

1. The sender creates an IP packet containing an IP header and data.
2. IPsec protects the payload using AH or ESP.
3. The original IP header remains visible.
4. The protected packet is transmitted over the network.
5. The receiver processes the IPsec information and recovers the original data.

**Transport Mode Packet Structure**

![alt text](image-16.png)

### **Characteristics**

- Protects only the payload of the original IP packet.
- Original IP header remains visible.
- Has less processing and packet overhead than tunnel mode.
- Generally used for host-to-host communication.

**Example:** Two computers communicating securely using IPsec.

## **B. Tunnel Mode**

### **Definition**

Tunnel Mode is an IPsec mode in which the **entire original IP packet (header + payload)** is protected and encapsulated inside a new IP packet.

A new outer IP header is added to route the packet to its destination.

### **Working**

1. The sender creates an original IP packet.
2. IPsec protects the complete original packet.
3. A new IP header is added to the protected packet.
4. The packet is transmitted through the network.
5. The receiver removes the outer header, processes IPsec protection and recovers the original packet.

**Tunnel Mode Packet Structure**
![alt text](image-15.png)

### **Characteristics**

- Protects the entire original IP packet.
- Adds a new outer IP header.
- Provides better protection for the original source and destination addresses.
- Commonly used in site-to-site VPNs and gateway-to-gateway communication.

**Example:** Two company networks connected securely over the Internet using VPN gateways.

## **Difference Between Transport Mode and Tunnel Mode**

| Transport Mode                      | Tunnel Mode                             |
| ----------------------------------- | --------------------------------------- |
| Protects only the IP payload.       | Protects the entire original IP packet. |
| Original IP header remains visible. | A new outer IP header is added.         |
| Less overhead.                      | More overhead.                          |
| Generally host-to-host.             | Commonly gateway-to-gateway.            |
| Suitable for direct communication.  | Suitable for VPN connections.           |

**Easy way to remember:**

- Transport Mode = Only data is protected.
- Tunnel Mode = Complete original packet is protected.

# **2. Internet Key Exchange Protocol (IKE)**

## **1. Introduction**

**Internet Key Exchange (IKE)** is a protocol used with IPsec to establish and manage Security Associations (SAs) and exchange cryptographic keys securely between communicating devices.

Before two devices can communicate securely using IPsec, they need to agree on security parameters and establish shared keys. IKE performs this task automatically.

IKE uses the **Internet Security Association and Key Management Protocol (ISAKMP) framework** and commonly uses Diffie-Hellman key exchange to establish shared secret key material.

**Main purpose:** To establish secure communication by negotiating security parameters and generating cryptographic keys.

## **2. Functions of IKE**

1. **Authentication:** Verifies the identity of communicating devices using pre-shared keys, digital certificates or other supported methods.
2. **Key Exchange:** Establishes shared secret key material using Diffie-Hellman.
3. **Security Association Establishment:** Negotiates and establishes IPsec Security Associations.
4. **Algorithm Negotiation:** Selects encryption, integrity and authentication algorithms.
5. **Key Management:** Creates, refreshes and manages cryptographic keys.
6. **Rekeying:** Helps replace keys and SAs before they expire.

## **3. Working of IKE**

IKE generally works in two major stages in IKEv1. These stages establish a secure channel first and then negotiate IPsec SAs.

### **Phase 1: Establishment of IKE SA**

In this phase, the two communicating devices establish a secure and authenticated communication channel.

Steps:

1. The initiator sends a request to the responder.
2. Both devices negotiate security parameters such as encryption and authentication algorithms.
3. They perform Diffie-Hellman key exchange to generate shared secret key material.
4. Both devices authenticate each other's identity.
5. A secure IKE Security Association is established.

**Result:** A secure channel is created for further negotiation.

### **Phase 2: Establishment of IPsec SA**

In this phase, the devices negotiate the actual security parameters required for IPsec communication.

Steps:

1. The devices negotiate IPsec security protocols such as AH or ESP.
2. They select encryption and integrity algorithms.
3. They establish the keys and parameters required for IPsec communication.
4. IPsec Security Associations are created.
5. Secure data transmission begins.

**Result:** IPsec SAs are established to protect actual network traffic.

## **4. IKE Working Diagram**
![alt text](image-14.png)

## **5. Versions of IKE**

IKE has two major versions:

### **A. IKEv1**

- Original version of the IKE protocol.
- Uses Phase 1 and Phase 2.
- Phase 1 has Main Mode and Aggressive Mode for establishing the IKE SA.
- Phase 2 uses Quick Mode to establish IPsec SAs.

### **B. IKEv2**

- Improved and simplified version of IKE.
- Uses fewer message exchanges.
- Provides better reliability and efficiency.
- Supports NAT traversal and rekeying.
- Commonly uses IKE_SA_INIT and IKE_AUTH exchanges to establish the IKE SA and authenticate peers; subsequent CREATE_CHILD_SA exchanges can establish or rekey IPsec SAs.

## **6. Advantages of IKE**

1. **Automatic Key Management:** Automatically generates and manages cryptographic keys.
2. **Secure Authentication:** Supports pre-shared keys and digital certificates.
3. **Strong Security:** Uses cryptographic algorithms and Diffie-Hellman key exchange.
4. **Easy Configuration:** Reduces the need for manual key configuration.
5. **Dynamic Rekeying:** Allows keys to be replaced periodically.
6. **IPsec Integration:** Makes secure VPN communication easier to establish.

## **7. Applications of IKE**

- Site-to-site VPNs.
- Remote access VPNs.
- Secure communication between network gateways.
- Enterprise network security.
- IPsec-based secure connections.

## **8. Conclusion**

IKE is an important protocol used with IPsec for secure key exchange and Security Association management. It authenticates communicating devices, negotiates security parameters and establishes cryptographic keys required for secure communication.

**Quick Revision – Important Points**

| Topic               | Remember                             |
| ------------------- | ------------------------------------ |
| Transport Mode      | Protects IP payload                  |
| Tunnel Mode         | Protects complete original IP packet |
| IKE                 | Establishes and manages keys and SAs |
| IKE Phase 1 (IKEv1) | Establishes secure IKE SA            |
| IKE Phase 2 (IKEv1) | Establishes IPsec SA                 |
| Diffie-Hellman      | Generates shared secret key material |
| IKEv2               | Improved version of IKE              |

**Exam tip:** For a 7–10 mark IKE question, explain its definition, functions, two phases of IKEv1, working diagram and IKE versions.