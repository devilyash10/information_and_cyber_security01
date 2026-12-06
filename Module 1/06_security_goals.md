# **Security Goals – Confidentiality, Integrity and Availability (CIA Triad)**

## **1. Introduction**

Security goals are the basic objectives of information security that ensure data and computer systems remain protected from unauthorized access, modification, and disruption.

The three main security goals are known as the **CIA Triad**:

1. Confidentiality
2. Integrity
3. Availability

![alt text](image-15.png)

## **2. Confidentiality**

### **Definition**

Confidentiality ensures that information is accessible only to authorized users and prevents unauthorized access or disclosure of sensitive data.

**In simple words:** Only the right person should be able to see the information.

### **Techniques to Maintain Confidentiality**

1. **Encryption:** Converts readable data into an unreadable format.
2. **Authentication:** Verifies the identity of users.
3. **Access Control:** Allows only authorized users to access information.
4. **Password Protection:** Prevents unauthorized access to accounts.

**Example:** In online banking, only the account holder should be able to view their account details and transaction information.

## **3. Integrity**

### **Definition**

Integrity ensures that information remains accurate, complete, and consistent throughout its storage and transmission. It prevents unauthorized modification or deletion of data.

**In simple words:** Data should not be changed without proper authorization.

### **Techniques to Maintain Integrity**

1. **Hash Functions:** Generate a fixed-size hash value to detect changes in data.
2. **Digital Signatures:** Help verify data authenticity and detect modifications.
3. **Checksums:** Detect accidental changes in transmitted data.
4. **Access Control:** Prevent unauthorized users from modifying information.

**Example:** In online banking, if a user transfers ₹1,000, an attacker should not be able to change the transaction amount to ₹10,000.

## **4. Availability**

### **Definition**

Availability ensures that information, applications, and services are accessible to authorized users whenever required.

**In simple words:** Systems and data should be available whenever users need them.

### **Techniques to Maintain Availability**

1. **Backup:** Maintains copies of important data to recover it when needed.
2. **Redundancy:** Uses additional servers or hardware to avoid service interruption.
3. **Disaster Recovery:** Helps restore systems after failures or disasters.
4. **Regular Maintenance:** Prevents system failures and improves reliability.
5. **DDoS Protection:** Protects systems from attacks that overload services.

**Example:** A banking website should remain accessible to customers even during heavy traffic or unexpected server failures.

## **5. Difference Between Confidentiality, Integrity and Availability**

| Confidentiality                         | Integrity                                     | Availability                                 |
| --------------------------------------- | --------------------------------------------- | -------------------------------------------- |
| Protects data from unauthorized access. | Protects data from unauthorized modification. | Ensures data is accessible when needed.      |
| Maintains privacy.                      | Maintains accuracy and correctness.           | Maintains accessibility.                     |
| Uses encryption and authentication.     | Uses hashing and digital signatures.          | Uses backups and redundancy.                 |
| Example: Password-protected account.    | Example: Correct bank transaction amount.     | Example: Banking server remains operational. |

## **6. Threats to the CIA Triad**

| Security Goal   | Common Threat                |
| --------------- | ---------------------------- |
| Confidentiality | Data theft, eavesdropping    |
| Integrity       | Data modification, tampering |
| Availability    | DoS, DDoS, hardware failure  |

## **Quick Revision**

![alt text](image-14.png)

**Easy memory trick:**

- Confidentiality = Don't let others SEE.
- Integrity = Don't let others CHANGE.
- Availability = Don't let others STOP access.

**Exam tip:** CIA Triad is an important 5–7 mark topic. Learn the definition, three security goals, techniques, examples, and the comparison table.