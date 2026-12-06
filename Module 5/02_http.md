# **2. Hypertext Transfer Protocol (HTTP)**

## **1. Introduction**

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for communication between web clients (such as browsers) and web servers.

It defines how requests and responses are exchanged between a client and a server to transfer web pages, images, videos and other resources.

HTTP follows a **request-response model**, where the client sends a request and the server returns a response.

**Example:** When a user opens a website in a browser, the browser sends an HTTP request to the web server, and the server returns the requested web page.

## **2. Working of HTTP**

HTTP communication takes place through the following steps:

1. **Client Request:** The browser sends an HTTP request to the web server.
2. **Server Processing:** The server receives and processes the request.
3. **Server Response:** The server sends an HTTP response containing the requested resource or an error message.
4. **Display:** The browser processes the response and displays the web page to the user.

### **HTTP Working Diagram**

![alt text](image-1.png)

## **3. Features of HTTP**

1. **Client-Server Architecture:** Communication takes place between a client and a web server.
2. **Request-Response Protocol:** The client sends requests, and the server returns responses.
3. **Stateless Protocol:** Each request is treated independently. HTTP does not automatically remember previous requests.
4. **Media Independent:** It can transfer different types of data, including HTML, images, audio and video.
5. **Extensible:** Additional features can be implemented using HTTP headers.
6. **Connection Management:** HTTP can use persistent connections to transfer multiple resources efficiently.

## **4. HTTP Request Methods**

HTTP uses different methods to specify the operation that the client wants to perform.

| Method | Purpose                                               |
| ------ | ----------------------------------------------------- |
| GET    | Retrieves data from the server.                       |
| POST   | Sends data to the server.                             |
| PUT    | Creates or replaces a resource.                       |
| DELETE | Deletes a resource.                                   |
| PATCH  | Partially updates a resource.                         |
| HEAD   | Retrieves response headers without the response body. |

**Example:**

When you open a website, the browser generally uses the GET method to request its web page.

## **5. HTTP Request and Response Structure**

### **A. HTTP Request**

An HTTP request generally contains:

1. **Request Line:** Contains the HTTP method, resource path and HTTP version.
2. **Headers:** Provide additional information such as content type and host.
3. **Blank Line:** Separates headers from the message body.
4. **Message Body:** Contains data sent to the server, mainly with methods such as POST and PUT.

Example:

```
GET /index.html HTTP/1.1
Host: www.example.com
Accept: text/html
```

### **B. HTTP Response**

An HTTP response generally contains:

1. **Status Line:** Contains HTTP version, status code and status message.
2. **Headers:** Provide information about the response.
3. **Blank Line:** Separates headers from the response body.
4. **Message Body:** Contains the requested content or error information.

Example:

```
HTTP/1.1 200 OK
Content-Type: text/html

<html>
  <body>Hello World</body>
</html>
```

## **6. HTTP Status Codes**

HTTP status codes indicate the result of a client's request.

| Code | Meaning               | Description                               |
| ---- | --------------------- | ----------------------------------------- |
| 200  | OK                    | Request successful.                       |
| 201  | Created               | Resource successfully created.            |
| 301  | Moved Permanently     | Resource has a new permanent URL.         |
| 400  | Bad Request           | Invalid client request.                   |
| 401  | Unauthorized          | Authentication is required or has failed. |
| 403  | Forbidden             | Server refuses access.                    |
| 404  | Not Found             | Requested resource does not exist.        |
| 500  | Internal Server Error | Server encountered an error.              |
| 503  | Service Unavailable   | Server is temporarily unavailable.        |

## **7. Versions of HTTP**

| Version  | Description                                                      |
| -------- | ---------------------------------------------------------------- |
| HTTP/0.9 | Original and very simple version, supporting basic GET requests. |
| HTTP/1.0 | Introduced headers, status codes and additional request methods. |
| HTTP/1.1 | Introduced persistent connections and improved performance.      |
| HTTP/2   | Introduced binary framing, multiplexing and header compression.  |
| HTTP/3   | Uses QUIC over UDP instead of TCP for transport.                 |

## **8. Advantages of HTTP**

1. Simple and widely supported protocol.
2. Supports different types of web resources.
3. Allows communication between different platforms.
4. Supports multiple request methods.
5. HTTP/2 and HTTP/3 provide improved communication performance.

## **9. Disadvantages of HTTP**

1. Basic HTTP does not encrypt transmitted data.
2. Information can be intercepted by attackers.
3. It does not provide built-in authentication of the server.
4. Sensitive information can be exposed if transmitted without proper security.

## **10. HTTP vs HTTPS**

| HTTP                                           | HTTPS                                                         |
| ---------------------------------------------- | ------------------------------------------------------------- |
| Hypertext Transfer Protocol.                   | Hypertext Transfer Protocol Secure.                           |
| Communication is not encrypted by HTTP itself. | HTTP communication is protected using TLS.                    |
| Uses port 80 by default.                       | Uses port 443 by default.                                     |
| Less secure for sensitive information.         | Provides encryption, authentication and integrity protection. |
| URL starts with `http://`.                     | URL starts with `https://`.                                   |

## **11. Conclusion**

HTTP is an important application-layer protocol used for transferring information between web browsers and web servers. It follows a request-response model and supports different methods for accessing and managing web resources. HTTPS improves HTTP security by using TLS encryption.

**Quick Revision – Module 5**

| Topic       | Remember                                      |
| ----------- | --------------------------------------------- |
| HTTP        | Application-layer communication protocol      |
| HTTP Model  | Client-Server, Request-Response               |
| HTTP Nature | Stateless                                     |
| GET         | Retrieve data                                 |
| POST        | Send data                                     |
| HTTP 200    | OK                                            |
| HTTP 404    | Not Found                                     |
| HTTP 500    | Internal Server Error                         |
| HTTPS       | HTTP secured using TLS                        |

**Important exam points:** URI vs URL, URL structure, HTTP working, request-response structure, HTTP methods, status codes and HTTP vs HTTPS.