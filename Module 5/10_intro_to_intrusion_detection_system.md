# **Introduction to Intrusion Detection System (IDS)**

### **1. Definition**

An **Intrusion Detection System (IDS)** is a security tool that monitors network traffic or computer systems to identify suspicious activities, unauthorized access and possible security attacks.

When an IDS detects a potential threat, it generates an **alert** and informs the system administrator.

In simple words, IDS works like a security alarm that continuously monitors a computer system or network and warns us when something suspicious happens.

### **2. Objectives of IDS**

The main objectives of an Intrusion Detection System are:

1. **Detect Attacks:** Identifies possible attacks such as unauthorized access, malware and network scanning.
2. **Monitor Activities:** Continuously monitors network traffic and system activities.
3. **Generate Alerts:** Notifies administrators when suspicious activities are detected.
4. **Protect Data:** Helps prevent data theft, modification and unauthorized access by enabling timely response.
5. **Maintain Security:** Helps administrators understand security incidents and improve system protection.

### **3. Working of IDS**

An IDS generally works through the following steps:

1. **Data Collection:** Collects information from network traffic, system logs and user activities.
2. **Data Analysis:** Examines collected data to identify suspicious patterns.
3. **Intrusion Detection:** Compares activities against known attack patterns or normal behaviour.
4. **Alert Generation:** Generates an alert if suspicious activity is detected.
5. **Reporting:** Provides information about the detected activity to the administrator.

### **Diagram**

![alt text](image-8.png)

### **4. Types of Intrusion Detection Systems**

IDS can be classified based on where they monitor activities.

**1. Network-Based IDS (NIDS)**

- Monitors network traffic flowing through a network.
- Detects suspicious packets, network attacks and unauthorized access attempts.
- Usually placed at important points in a network.
- Example: Detecting unusual network traffic or port scanning.

**2. Host-Based IDS (HIDS)**

- Installed on an individual computer or server.
- Monitors system logs, files, processes and user activities.
- Detects unauthorized changes to system files.
- Example: Detecting an unexpected modification to an important system file.

**3. Protocol-Based IDS (PIDS)**

- Monitors and analyzes communication protocols.
- Detects suspicious or abnormal protocol activities.
- Example: Monitoring HTTP requests to identify unusual web communication.

### **5. Detection Techniques**

IDS mainly uses two techniques to identify intrusions:

**1. Signature-Based Detection**

- Compares current activities with a database of known attack patterns or signatures.
- Detects known attacks accurately when matching signatures are available.
- Cannot easily detect new or unknown attacks for which no signature exists.

**Example:** Detecting a known malware pattern by matching it against its stored signature.

**2. Anomaly-Based Detection**

- Learns or defines normal system behaviour.
- Identifies activities that differ significantly from normal behaviour.
- Can detect previously unknown attacks.
- May generate false alarms when legitimate activities appear unusual.

**Example:** Detecting an unusual increase in network traffic at an unexpected time.

### **6. Advantages of IDS**

1. Detects unauthorized access and suspicious activities.
2. Provides real-time or near-real-time security alerts.
3. Helps identify network attacks and system vulnerabilities.
4. Maintains logs that help in security investigation.
5. Improves overall network and system security.

### **7. Limitations of IDS**

1. It may generate false alarms.
2. Signature-based IDS may fail to detect unknown attacks.
3. It requires regular updates and maintenance.
4. It generally detects and alerts but does not automatically block attacks.
5. Monitoring large networks can require significant resources.

### **8. Difference Between IDS and IPS**

| IDS                                    | IPS                                         |
| -------------------------------------- | ------------------------------------------- |
| Intrusion Detection System             | Intrusion Prevention System                 |
| Detects suspicious activities.         | Detects and prevents suspicious activities. |
| Generates alerts.                      | Can automatically block malicious traffic.  |
| Usually operates in monitoring mode.   | Usually placed inline with network traffic. |
| Does not normally stop traffic itself. | Can drop packets or block connections.      |

**Conclusion:** An Intrusion Detection System is an important security mechanism that monitors computer systems and networks to identify suspicious activities. It helps administrators detect attacks early and take appropriate security measures.

**Easy way to remember:** IDS = Detect and Alert; IPS = Detect and Prevent.