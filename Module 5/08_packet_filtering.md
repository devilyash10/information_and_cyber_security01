
# **8. Packet Filters (Packet Filtering Firewall)**

## **1. Introduction**

A **Packet Filtering Firewall** is a type of firewall that examines network packets and decides whether to allow or block them based on predefined rules.

It works mainly at the **Network Layer (Layer 3)** and Transport Layer (Layer 4) of the OSI model.

It checks information such as:

- Source IP address.
- Destination IP address.
- Source port number.
- Destination port number.
- Protocol (TCP, UDP, ICMP).

**Simple Example:**

An organization wants to block incoming traffic from an unknown IP address. The packet filtering firewall checks the source IP address of every packet and blocks packets coming from that address.

## **2. Working of Packet Filtering Firewall**

1. A packet arrives at the firewall.
2. The firewall examines the packet header.
3. It checks the source and destination IP addresses.
4. It checks the port number and protocol.
5. It compares these details with predefined firewall rules.
6. If the packet matches an allowed rule, it is forwarded; otherwise, it is blocked.

### **Diagram**

![alt text](image-5.png)

## **3. Types of Packet Filtering**

### **A. Static Packet Filtering**

- Uses predefined rules configured by the network administrator.
- Examines each packet independently.
- Rules generally remain unchanged until manually updated.
- Does not track the state of network connections.

**Example:** Blocking all incoming packets from a particular IP address.

### **B. Dynamic Packet Filtering**

- Allows filtering rules to change dynamically according to network conditions or configured policies.
- Can create temporary rules for authorized communication.
- Provides more flexibility than fixed static rules.

**Note:** Stateful inspection is a more advanced approach that tracks connection states and permits packets based on the context of an established connection.

## **4. Characteristics of Packet Filtering Firewall**

1. **Header Inspection:** Examines packet header information.
2. **Rule-Based Filtering:** Makes decisions according to predefined rules.
3. **Fast Processing:** Usually requires less processing than application-level gateways.
4. **Network-Level Protection:** Controls traffic entering and leaving a network.
5. **Simple Configuration:** Basic packet filtering rules are relatively easy to configure.

## **5. Advantages of Packet Filtering Firewall**

1. **High Speed:** Processes packets quickly because it examines mainly header information.
2. **Low Cost:** Requires fewer resources than application-level gateways.
3. **Easy Implementation:** Basic filtering rules are simple to configure.
4. **Network Protection:** Blocks unwanted traffic based on IP addresses, ports and protocols.
5. **Low Overhead:** Does not require detailed inspection of application data.

## **6. Disadvantages of Packet Filtering Firewall**

1. **Limited Inspection:** Cannot normally inspect the actual application data in basic packet filtering.
2. **IP Spoofing:** Attackers may manipulate source IP addresses to bypass poorly configured rules.
3. **No Application-Level Understanding:** Cannot identify malicious commands or content inside permitted application traffic.
4. **Limited Connection Awareness:** Basic stateless packet filters do not track active connections.
5. **Complex Rules:** Large networks may require many filtering rules, making management difficult.

## **7. Applications**

- Blocking unauthorized IP addresses.
- Restricting access to specific ports.
- Controlling TCP, UDP and ICMP traffic.
- Protecting private networks.
- Filtering incoming and outgoing network packets.

## **9. Difference Between Application-Level Gateway and Packet Filtering Firewall**

| Application-Level Gateway                    | Packet Filtering Firewall                                      |
| -------------------------------------------- | -------------------------------------------------------------- |
| Works at Application Layer (Layer 7).        | Works mainly at Network and Transport Layers (Layers 3 and 4). |
| Examines application-level data.             | Examines packet header information.                            |
| Acts as an intermediary or proxy.            | Filters packets according to rules.                            |
| Provides detailed application-level control. | Provides basic network traffic control.                        |
| Generally slower due to detailed inspection. | Generally faster due to simpler inspection.                    |
| Requires more resources.                     | Requires fewer resources.                                      |
| Example: HTTP proxy firewall.                | Example: IP and port-based packet filter.                      |

**Quick Revision – Remember for Exams**

**Application-Level Gateway**

- Also called Application Proxy Firewall.
- Works at Layer 7.
- Inspects application requests and commands.
- Uses proxy-based communication.
- Provides detailed application-level filtering.

**Packet Filtering Firewall**

- Works mainly at Layers 3 and 4.
- Checks source IP, destination IP, ports and protocols.
- Uses predefined filtering rules.
- Fast and requires fewer resources.
- Basic packet filtering does not inspect application content.

**Memory Trick:**

- Application Gateway = Checks *what the application is doing*.
- Packet Filter = Checks *where the packet is coming from and going to*.

**Exam tip:** Both topics can be asked separately for 5 marks or together as a comparison question. Focus especially on their working diagrams, advantages, disadvantages and differences.