# **3. Cookies**

## **1. Introduction**

A **Cookie** is a small piece of data stored by a web browser on a user's device by a website. It is used to remember information about the user and maintain information between multiple HTTP requests.

Since HTTP is a stateless protocol, the server does not automatically remember previous requests. Cookies help websites maintain user sessions and remember user preferences.

**Example:** When you log in to a website, a cookie may store a session identifier so that you do not need to log in again every time you visit another page.

## **2. Working of Cookies**

Cookies work through communication between the web browser and web server.

1. A user visits a website.
2. The server sends a cookie to the browser through the HTTP response.
3. The browser stores the cookie on the user's device.
4. When the user visits the same website again, the browser sends the cookie with the HTTP request.
5. The server reads the cookie and identifies the user's session or preferences.

### **Diagram**

![alt text](image-2.png)

## **3. Types of Cookies**

### **A. Session Cookies**

- Temporary cookies stored in the browser.
- Usually deleted when the browser session ends.
- Used to maintain login sessions and temporary user information.

### **B. Persistent Cookies**

- Remain stored for a specified period.
- Have an expiry date or maximum age.
- Used to remember login preferences, language and user settings.

### **C. First-Party Cookies**

- Created by the website directly visited by the user.
- Used for login sessions, preferences and website functionality.

### **D. Third-Party Cookies**

- Created by a domain different from the website being visited.
- Traditionally used for advertising and tracking users across websites.

## **4. Important Cookie Attributes**

Cookies have several security-related attributes:

| Attribute | Purpose                                                    |
| --------- | ---------------------------------------------------------- |
| Secure    | Sends the cookie only over secure HTTPS connections.       |
| HttpOnly  | Prevents JavaScript from directly accessing the cookie.    |
| SameSite  | Controls when cookies are sent with cross-site requests.   |
| Expires   | Specifies the cookie's expiry date.                        |
| Max-Age   | Specifies how long the cookie remains valid.               |
| Domain    | Specifies which domain can receive the cookie.             |
| Path      | Specifies the URL path for which the cookie is applicable. |

## **5. Advantages of Cookies**

1. **Session Management:** Maintains user login sessions.
2. **Personalization:** Remembers user preferences and settings.
3. **Convenience:** Saves information such as language and shopping cart contents.
4. **User Experience:** Helps websites provide customized services.
5. **Tracking:** Helps analyze website usage and visitor behaviour.

## **6. Disadvantages of Cookies**

1. **Privacy Issues:** Cookies can be used to track user activities.
2. **Cookie Theft:** Attackers may steal session cookies and misuse them.
3. **Security Risks:** Poorly protected cookies can expose sensitive session information.
4. **Limited Storage:** Cookies have limited storage capacity.
5. **User Control:** Users can block or delete cookies, which may affect website functionality.

## **7. Security Measures for Cookies**

- Use HTTPS and the Secure attribute.
- Set the HttpOnly attribute for sensitive session cookies.
- Use the SameSite attribute to reduce cross-site request risks.
- Avoid storing passwords and sensitive personal information directly in cookies.
- Use secure session management and regenerate session IDs after login.

**Conclusion:** Cookies are important for maintaining user sessions and storing website preferences. However, they must be configured securely to protect user privacy and prevent session hijacking.

## **Quick Revision – Module 5**

**Cookies**

- Small data stored in the browser.
- Maintain sessions and remember preferences.
- Types: Session, Persistent, First-party and Third-party.
- Important attributes: Secure, HttpOnly and SameSite.