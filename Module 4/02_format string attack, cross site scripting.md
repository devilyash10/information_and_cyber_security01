# **Module 4 – Software Vulnerabilities**

## **1. Format String Attack**

### **1. Definition**

A **Format String Attack** is a type of software vulnerability that occurs when a program directly uses user-controlled input as a format string without proper validation.

It is commonly associated with programming languages such as C and C++.

An attacker can exploit this weakness to read sensitive information from memory, modify memory in some circumstances, or crash the application.

**Example:** In C, the `printf()` function is used to display formatted output. If a programmer directly passes user input to `printf()` as the format string, an attacker may misuse format specifiers such as `%x`, `%s` or `%n`.

### **2. Understanding Format String Attack**

A format string tells a program how to display data.

Common format specifiers in C are:

| Format Specifier | Meaning                                                      |
| ---------------- | ------------------------------------------------------------ |
| `%d`             | Displays an integer                                          |
| `%f`             | Displays a floating-point number                             |
| `%c`             | Displays a character                                         |
| `%s`             | Displays a string                                            |
| `%x`             | Displays a hexadecimal value                                 |
| `%n`             | Writes the number of characters printed to a memory location |

The vulnerability occurs when user input is treated as a format string instead of ordinary text.

### **3. Working of Format String Attack**

1. A program accepts input from the user.
2. The programmer directly uses that input as a format string.
3. An attacker provides specially crafted input containing format specifiers.
4. The program interprets these specifiers instead of displaying them as normal text.
5. Depending on the vulnerability, the attacker may read memory, modify memory or crash the application.

### **4. Example**

**Vulnerable C code:**

```
#include <stdio.h>

int main() {
    char name[100];

    printf("Enter your name: ");
    fgets(name, sizeof(name), stdin);

    printf(name);  // Vulnerable statement

    return 0;
}
```

Here, `printf(name)` is unsafe because user input is directly treated as the format string.

**Correct code:**

```
printf("%s", name);
```

Here, `%s` tells `printf()` to display the input as an ordinary string.

### **5. Effects of Format String Attack**

1. **Information Disclosure:** May reveal sensitive information from memory.
2. **Memory Modification:** May allow an attacker to modify memory in vulnerable programs.
3. **Application Crash:** May cause the application to terminate.
4. **Unauthorized Code Execution:** In certain vulnerable conditions, it may help an attacker execute malicious code.

### **6. Prevention of Format String Attack**

- Never use user input directly as a format string.
- Use fixed format strings such as `printf("%s", input)`.
- Validate and sanitize user input where appropriate.
- Use compiler security warnings and static code analysis.
- Keep software and libraries updated.
- Follow secure coding practices.

**Conclusion:** A Format String Attack exploits improper handling of formatted input and output functions. Using fixed format strings and secure programming practices helps prevent this vulnerability.

## **2. Cross-Site Scripting (XSS)**

### **1. Definition**

**Cross-Site Scripting (XSS)** is a web security vulnerability in which an attacker injects malicious scripts, usually JavaScript, into a trusted website.

When another user visits the affected page, the injected script executes in their browser under the security context of that website.

It can be used to steal session information, perform unauthorized actions or modify webpage content.

**Example:** An attacker inserts a malicious script into a website's comment section. When another user opens that page, the script executes in their browser.

### **2. Working of XSS Attack**

1. The attacker identifies a website that does not properly validate or encode user input.
2. The attacker submits malicious JavaScript through an input field, comment section or URL.
3. The website stores or displays the malicious script without proper protection.
4. Another user visits the affected webpage.
5. The browser executes the injected script.
6. The attacker may misuse the user's session or perform other malicious activities.

### **Diagram**

![alt text](image-2.png)
### **3. Types of XSS Attacks**

**1. Stored XSS (Persistent XSS)**

- The attacker injects malicious scripts into a website's database.
- The script remains stored on the server.
- It executes whenever another user visits the affected page.

**Example:** A malicious JavaScript script is stored in a website's comment section and executes whenever users view that comment.

**2. Reflected XSS (Non-Persistent XSS)**

- The malicious script is included in a request, such as a URL parameter.
- The website immediately reflects the unsafe input in its response.
- The script executes when the victim opens the specially crafted link.

**Example:** A search page displays user-provided search text without properly encoding it.

**3. DOM-Based XSS**

- Occurs due to insecure JavaScript code running in the browser.
- The vulnerability exists in the way the webpage modifies the Document Object Model (DOM).
- User-controlled data is inserted into the page in an unsafe manner.

**Example:** A webpage reads data from the URL and inserts it into the page using an unsafe DOM operation.

### **4. Effects of XSS Attacks**

1. **Session Hijacking:** Attackers may steal session information if it is accessible to scripts.
2. **Data Theft:** Sensitive information may be exposed.
3. **Website Defacement:** The attacker may modify webpage content as seen by users.
4. **Unauthorized Actions:** Scripts may perform actions using the victim's active session.
5. **Phishing:** Fake login forms may be displayed on trusted websites.

### **5. Prevention of XSS Attacks**

1. **Input Validation:** Validate user input according to expected data formats.
2. **Output Encoding:** Encode untrusted data before displaying it in HTML, JavaScript or other contexts.
3. **Content Security Policy (CSP):** Restrict the sources from which scripts can execute.
4. **Avoid Unsafe DOM Operations:** Use safe methods to insert text into webpages instead of treating user input as HTML.
5. **Use Secure Frameworks:** Use frameworks that automatically escape output.
6. **HttpOnly Cookies:** Prevent JavaScript from directly accessing cookies marked HttpOnly. However, this alone does not prevent XSS.
7. **Security Testing:** Regularly test web applications for XSS vulnerabilities.

### **6. Conclusion**

Cross-Site Scripting is a web security vulnerability that allows attackers to inject malicious scripts into trusted websites. These scripts execute in the browsers of users visiting the affected pages. Input validation, output encoding and Content Security Policy help prevent XSS attacks.

## **Quick Revision: Format String Attack vs XSS**

| Format String Attack                      | Cross-Site Scripting                                    |
| ----------------------------------------- | ------------------------------------------------------- |
| Software-level vulnerability.             | Web application vulnerability.                          |
| Targets formatted input/output functions. | Targets unsafe handling of web content.                 |
| Commonly affects C/C++ programs.          | Commonly affects websites and web applications.         |
| May expose or modify memory.              | May steal session data or perform unauthorized actions. |
| Use fixed format strings.                 | Use output encoding and CSP.                            |

**Easy way to remember:**

- **Format String Attack:** Misuses formatting instructions in a program.
- **XSS:** Injects malicious scripts into a webpage.