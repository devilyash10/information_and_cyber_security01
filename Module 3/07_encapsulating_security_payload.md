# **Encapsulating Security Payload (ESP)**

## **1. Introduction**

**Encapsulating Security Payload (ESP)** is one of the two main security protocols of IPsec. It provides security to IP packets by encrypting data and optionally providing authentication and integrity protection.

ESP is mainly used to ensure **confidentiality, data integrity, authentication and anti-replay protection** during network communication.

It is commonly used in VPNs to secure communication over the Internet.

- ESP operates at the Network Layer through IPsec.
- Its IP protocol number is **50**.
- It supports both Transport Mode and Tunnel Mode.

## **2. Security Services Provided by ESP**

1. **Confidentiality:** ESP encrypts the packet payload so unauthorized users cannot read the transmitted information.
2. **Data Integrity:** Ensures that data has not been modified during transmission.
3. **Authentication:** Verifies the origin of the protected packet.
4. **Anti-Replay Protection:** Prevents attackers from capturing and retransmitting previously transmitted packets.

*Note:* Authentication and integrity protection are optional in ESP, but are commonly used together with encryption.

## **3. ESP Packet Format**

An ESP packet consists of the following fields:

## **ESP Packet Structure**
![alt text](image-13.png)

### **Explanation of ESP Fields**

1. **Security Parameter Index (SPI):** Identifies the Security Association (SA) used for processing the packet.
2. **Sequence Number:** Maintains packet sequence numbers and helps prevent replay attacks.
3. **Payload Data:** Contains the actual data being transmitted. It is encrypted by ESP.
4. **Padding:** Adds extra bytes to satisfy encryption or alignment requirements.
5. **Pad Length:** Specifies the number of padding bytes added.
6. **Next Header:** Identifies the type of data contained in the payload, such as TCP, UDP or an IP packet.
7. **Authentication Data:** Provides integrity and authentication protection when an applicable authentication mechanism is used.

## **4. Working of ESP**

ESP works through the following steps:

1. **Packet Creation:** The sender creates an IP packet containing the data to be transmitted.
2. **ESP Header Addition:** ESP adds its header, including SPI and Sequence Number.
3. **Encryption:** The payload and ESP trailer are encrypted using the selected encryption algorithm and key.
4. **Authentication:** If integrity and authentication are enabled, ESP generates authentication data for the protected packet.
5. **Transmission:** The protected packet is transmitted over the network.
6. **Decryption:** The receiver identifies the Security Association using SPI and decrypts the protected data.
7. **Verification:** The receiver checks integrity and sequence information to ensure the packet is valid and not a replay.

## **5. Modes of ESP**

ESP supports two modes:

### **A. Transport Mode**

- Encrypts and protects the IP packet payload.
- Original IP header remains visible.
- Generally used for host-to-host communication.

### **B. Tunnel Mode**

- Protects the entire original IP packet.
- Adds a new outer IP header.
- Commonly used in VPN connections between networks.

## **6. Advantages of ESP**

1. Provides confidentiality through encryption.
2. Protects data integrity and authenticates packet origin when enabled.
3. Helps prevent replay attacks.
4. Supports both transport and tunnel modes.
5. Widely used in secure VPN communication.

## **7. ESP vs AH**

| ESP                                   | AH                                    |
| ------------------------------------- | ------------------------------------- |
| Encapsulating Security Payload        | Authentication Header                 |
| Provides encryption                   | Does not provide encryption           |
| Provides confidentiality              | Does not provide confidentiality      |
| Supports integrity and authentication | Provides integrity and authentication |
| Protocol number 50                    | Protocol number 51                    |
| Commonly used in VPNs                 | Less commonly used                    |

## **Conclusion**

Encapsulating Security Payload (ESP) is an important IPsec protocol that protects network communication using encryption and optional authentication and integrity mechanisms. It supports transport and tunnel modes and is widely used in VPNs for secure data transmission.

**Quick Revision – Remember**

- ESP = Encryption + optional Authentication + Integrity.
- SPI = Identifies Security Association.
- Sequence Number = Prevents replay attacks.
- Payload Data = Encrypted data.
- Next Header = Identifies the payload type.
- Protocol Number = **50**.