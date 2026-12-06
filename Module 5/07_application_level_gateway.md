# **7. Application-Level Gateway (Application Proxy Firewall)**

## **1. Introduction**

An **Application-Level Gateway** is a type of firewall that works at the **Application Layer (Layer 7)** of the OSI model.

It acts as an intermediary between a client and a server. Instead of allowing direct communication, it receives the client's request, examines it and then forwards the request to the destination server if it satisfies the security rules.

It is also known as an **Application Proxy Firewall**.

**Simple Example:**

Suppose an employee wants to access a website from an office computer. Instead of connecting directly to the website, the request first goes to the Application-Level Gateway. The gateway checks the request and decides whether the employee is allowed to access that website.

## **2. Working of Application-Level Gateway**

An Application-Level Gateway works as follows:

1. **Client Request:** The client sends a request to access an application or website.
2. **Gateway Receives Request:** The gateway receives the request instead of allowing direct communication with the server.
3. **Request Inspection:** It examines application-level information such as HTTP requests, URLs, commands and other application data.
4. **Security Checking:** It checks whether the request follows the configured security policies.
5. **Forwarding Request:** If the request is permitted, the gateway creates or uses a separate connection to the destination server.
6. **Response Forwarding:** The server sends its response to the gateway, which checks and forwards it to the client.

### **Diagram**

![alt text](image-4.png)

## **3. Characteristics of Application-Level Gateway**

1. **Application Layer Filtering:** Examines application-specific information such as HTTP, FTP and SMTP traffic.
2. **Proxy-Based Communication:** Acts as an intermediary between clients and destination servers.
3. **Detailed Inspection:** Can inspect application requests and commands instead of checking only IP addresses and ports.
4. **Access Control:** Allows or blocks requests according to application-level security policies.
5. **Connection Management:** Maintains separate connections between the client and gateway and between the gateway and server.

## **4. Advantages**

1. **High Security:** Provides detailed inspection of application-level traffic.
2. **Access Control:** Can restrict specific websites, services and application commands.
3. **Hides Internal Network:** External servers generally see the proxy's address instead of the original internal client address.
4. **Content Filtering:** Can block unwanted or suspicious application requests.
5. **Logging:** Maintains detailed records of application-level activities.

## **5. Disadvantages**

1. **Slow Performance:** Detailed inspection requires additional processing.
2. **High Cost:** Requires more resources than basic packet filtering.
3. **Configuration Complexity:** Different applications may require specific proxy configurations.
4. **Limited Application Support:** May not support every application or protocol.
5. **Single Point of Failure:** If the gateway fails, communication through it may stop.

## **6. Applications**

- Controlling employee access to websites.
- Filtering HTTP and FTP traffic.
- Protecting web applications.
- Monitoring application-level communication.
- Restricting unauthorized application commands.

**Memory Trick:**

- Application Gateway = Checks *what the application is doing*.


**Quick Revision – Remember for Exams**

**Application-Level Gateway**

- Also called Application Proxy Firewall.
- Works at Layer 7.
- Inspects application requests and commands.
- Uses proxy-based communication.
- Provides detailed application-level filtering.