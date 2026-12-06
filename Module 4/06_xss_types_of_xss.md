# **Cross-Site Scripting (XSS) and Its Types**

## **1. Definition of XSS**

**Cross-Site Scripting (XSS)** is a web application security vulnerability in which an attacker injects malicious scripts, usually JavaScript, into a trusted website.

When another user visits the affected webpage, the injected script executes in the user's browser under the security context of that website.

XSS attacks can be used to steal session information, modify webpage content, perform unauthorized actions and display fake login forms.

**Example:** An attacker inserts a malicious JavaScript script into a website's comment section. When another user opens that page, the script executes in their browser.

## **2. Working of XSS Attack**

XSS generally works through the following steps:

1. **Identify Vulnerable Website:** The attacker finds a website that does not properly handle user input.
2. **Inject Malicious Script:** The attacker inserts malicious JavaScript through a comment box, search field or URL.
3. **Website Processes Input:** The website stores or displays the unsafe input without proper protection.
4. **Victim Visits Website:** Another user opens the affected webpage.
5. **Script Execution:** The browser executes the injected script.
6. **Attack:** The script may steal accessible information or perform unauthorized actions.

### **Diagram**

![alt text](image-8.png)

## **3. Types of XSS Attacks**

There are three main types of Cross-Site Scripting attacks.

### **1. Stored XSS (Persistent XSS)**

**Definition:** Stored XSS occurs when an attacker injects malicious scripts into a website, and the website stores those scripts in its database or another persistent storage location.

Whenever another user visits the affected webpage, the stored script is delivered and executed in their browser.

**Working:**

1. Attacker enters malicious JavaScript into a website's comment or feedback section.
2. The website stores the malicious input in its database.
3. Another user visits the webpage.
4. The website retrieves and displays the stored content without proper encoding.
5. The malicious script executes in the user's browser.

**Example:** A malicious script is stored in a blog's comment section and executes whenever visitors view that comment.

**Prevention:**

- Validate user input.
- Apply proper output encoding.
- Sanitize HTML when user-generated HTML is allowed.
- Use Content Security Policy (CSP).

### **2. Reflected XSS (Non-Persistent XSS)**

**Definition:** Reflected XSS occurs when malicious input is sent to a website through a request, and the website immediately includes that input in its response without proper encoding.

The malicious script executes when a victim opens a specially crafted link or submits a manipulated request.

**Working:**

1. Attacker creates a specially crafted URL containing malicious input.
2. Attacker sends the link to the victim.
3. Victim clicks the link.
4. The vulnerable website reflects the malicious input in its response.
5. The browser executes the script.

**Example:** A search webpage displays the user's search query without proper output encoding. An attacker creates a malicious search link and tricks another user into opening it.

**Prevention:**

- Apply proper output encoding.
- Validate user input.
- Avoid inserting untrusted input directly into HTML.
- Use CSP as an additional security layer.

### **3. DOM-Based XSS**

**Definition:** DOM-Based XSS occurs when client-side JavaScript processes untrusted user input and inserts it into the webpage in an unsafe manner.

DOM stands for **Document Object Model**, which represents the structure of a webpage.

In this attack, the vulnerability exists in the client-side JavaScript code.

**Working:**

1. A webpage receives untrusted data, such as information from a URL.
2. JavaScript reads this data.
3. The application inserts the data into the webpage using an unsafe DOM operation.
4. The browser interprets the inserted content as executable code.
5. The malicious script runs in the victim's browser.

**Example:** A webpage reads a value from the URL and inserts it into the page using an unsafe method such as `innerHTML`.

**Prevention:**

- Use safe DOM methods such as `textContent`.
- Avoid unsafe methods such as `innerHTML` for untrusted data.
- Validate and sanitize input where necessary.
- Use CSP.

## **4. Difference Between Three Types of XSS**

| Basis     | Stored XSS                         | Reflected XSS                                | DOM-Based XSS                                 |
| --------- | ---------------------------------- | -------------------------------------------- | --------------------------------------------- |
| Storage   | Script is stored persistently.     | Script is reflected in the response.         | Usually processed on the client side.         |
| Location  | Server-side storage is involved.   | Server response reflects unsafe input.       | Client-side JavaScript/DOM.                   |
| Execution | When users visit affected content. | When victims open a crafted request or link. | When unsafe client-side code processes input. |
| Example   | Malicious comment.                 | Malicious search link.                       | Unsafe `innerHTML` operation.                 |

## **5. Effects of XSS Attacks**

1. **Session Hijacking:** Attackers may steal accessible session information.
2. **Data Theft:** Sensitive information may be exposed.
3. **Website Defacement:** Attackers may modify webpage content.
4. **Unauthorized Actions:** Scripts may perform actions using the victim's active session.
5. **Phishing:** Fake login forms may be displayed on trusted websites.

## **6. Prevention of XSS Attacks**

- **Input Validation:** Validate user input according to expected formats.
- **Output Encoding:** Encode untrusted data before displaying it on webpages.
- **Content Security Policy (CSP):** Restrict the sources from which scripts can execute.
- **Secure DOM Operations:** Use safe methods to insert user data into webpages.
- **HttpOnly Cookies:** Prevent JavaScript from directly reading cookies marked HttpOnly.
- **Security Testing:** Regularly test web applications for XSS vulnerabilities.

## **7. Conclusion**

Cross-Site Scripting is a serious web application vulnerability that allows attackers to inject malicious scripts into trusted websites. These scripts execute in the browsers of users visiting affected pages. The three main types are Stored XSS, Reflected XSS and DOM-Based XSS. Proper output encoding, secure DOM handling and CSP help prevent these attacks.

**Quick Revision – Remember for Exams**

- **Stored XSS:** Malicious script is stored on the website.
- **Reflected XSS:** Malicious input is immediately reflected in the response.
- **DOM-Based XSS:** Unsafe client-side JavaScript modifies the webpage.

**Memory trick:**

- Stored = Saved
- Reflected = Returned
- DOM-Based = Browser-side