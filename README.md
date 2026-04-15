# 📱 Mobile Application Traffic Audit

## 🔍 Objective
The objective of this project is to analyze mobile/web application network traffic and determine whether sensitive data is transmitted securely using HTTPS or insecurely using HTTP.

---

## 🛠️ Tools Used
- Burp Suite (Proxy Tool)
- Burp Browser and mobile
- Laptop (Windows)

---

## ⚙️ Methodology

1. Installed and configured Burp Suite
2. Enabled proxy listener on port 8080
3. Used Burp’s built-in browser and moblie to capture traffic
4. Accessed both HTTP and HTTPS websites
5. Monitored requests in HTTP history
6. Analyzed whether data is encrypted or not

---

## 📊 Analysis

### 🔴 HTTP (Insecure)
- URL: `http://example.com`
- No encryption (No TLS)
- Data can be intercepted

➡️ This shows that HTTP transmits data in plain text and is not secure.

---

### 🟢 HTTPS (Secure)
- URL: `https://example.com`
- Uses TLS encryption
- Data is protected

➡️ This ensures secure communication and prevents data interception.

---

## 💡 Observations
- HTTP traffic is not encrypted and is vulnerable to attacks
- HTTPS traffic uses encryption and is secure
- Modern websites enforce HTTPS for better security

---

## 🎯 Conclusion
This project demonstrates that HTTPS is essential for secure communication. Applications using HTTP may expose sensitive data, making them vulnerable to interception and attacks.

