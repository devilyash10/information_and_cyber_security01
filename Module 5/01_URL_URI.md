# **1. Uniform Resource Locator (URL) and Uniform Resource Identifier (URI)**

## **1. Introduction**

On the Internet, millions of resources such as web pages, images, videos and documents are available. To identify and access these resources, the web uses **Uniform Resource Identifier (URI)** and **Uniform Resource Locator (URL)**.

Both are used to identify resources on the Internet, but they have slightly different meanings.

### **A. Uniform Resource Identifier (URI)**

**URI (Uniform Resource Identifier)** is a standard string used to identify a resource on the Internet or another network.

A URI identifies a resource either by its name, its location, or both.

**Example:**

`https://www.example.com/products/mobile.html`

This URI identifies a particular web page.

### **B. Uniform Resource Locator (URL)**

**URL (Uniform Resource Locator)** is a type of URI that specifies the location of a resource and the method or protocol used to access it.

It tells the browser where the resource is located and how to retrieve it.

**Example:**

`https://www.google.com`

Here:

- `https` specifies the protocol.
- `www.google.com` specifies the domain name.

## **2. Structure of a URL**

A URL generally consists of the following components:
![alt text](image.png)

## **3. Difference Between URI and URL**

| URI                               | URL                                                      |
| --------------------------------- | -------------------------------------------------------- |
| Uniform Resource Identifier.      | Uniform Resource Locator.                                |
| Identifies a resource.            | Identifies a resource by its location and access method. |
| Can identify by name or location. | Specifies where and how to access a resource.            |
| It is the broader concept.        | It is a subset of URI.                                   |
| Example: `urn:isbn:9780131103627` | Example: `https://example.com/book`                      |

**Important relationship:**

All URLs are URIs, but not all URIs are URLs.

### **4. Uses of URI and URL**

1. Identifying web pages and online resources.
2. Accessing websites through browsers.
3. Linking different web pages using hyperlinks.
4. Identifying resources in web APIs.
5. Locating images, videos and documents on the Internet.

### **5. Conclusion**

URI and URL are important components of web technology. URI identifies a resource, whereas URL specifies the location and access method of that resource. They help browsers and applications identify and access resources over the Internet.

| Topic       | Remember                                      |
| ----------- | --------------------------------------------- |
| URI         | Identifies a resource                         |
| URL         | Specifies resource location and access method |