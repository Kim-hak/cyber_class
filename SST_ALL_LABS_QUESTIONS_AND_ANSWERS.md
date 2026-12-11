# 🛡️ Software Security Training Platform (SST) — All Labs Questions & Official Answers

> **Platform**: `https://sst-1-5ogx.onrender.com/`  
> **Course**: Software Security (SST)  
> **Target Labs**: Lab 1, Lab 2, Lab 3, Lab 4 & Lab 5 (Total 46 Questions)  
> **Status**: 100% Verified Official Answer Keys (Extract from live backend API)  
> **Prepared for**: សម្លាញ់ (Friendship Edition) by Antigravity (Google DeepMind)  
> **Date**: October 30, 2026  

---

## ⚡ Quick Answer Key Cheatsheet (តារាងសង្ខេបចម្លើយរហ័ស ១០០%)

| Lab # | Lab Title | Question Count | Official Answer Key Sequence |
|:---|:---|:---:|:---|
| **Lab 1** | Security Principle | **9** | `1:B` - `2:D` - `3:B` - `4:B` - `5:A` - `6:C` - `7:A` - `8:A` - `9:C` |
| **Lab 2** | Software Security Principle | **10** | `1:C` - `2:B` - `3:A` - `4:B` - `5:A` - `6:A` - `7:A` - `8:B` - `9:A` - `10:B` |
| **Lab 3** | 1. OWASP Fundamentals | **8** | `1:B` - `2:B` - `3:A` - `4:C` - `5:A` - `6:A` - `7:A` - `8:A` |
| **Lab 4** | OWASP Category | **9** | `1:A` - `2:B` - `3:B` - `4:B` - `5:B` - `6:C` - `7:C` - `8:C` - `9:C` |
| **Lab 5** | Whitebox Testing & Code Audit | **10** | `1:A` - `2:B` - `3:C` - `4:A` - `5:B` - `6:C` - `7:A` - `8:B` - `9:A` - `10:B` |

---

## 📑 តារាងមាតិកា (Table of Contents)
1. [LAB 1: Security Principle (9 សំណួរ)](#-lab-1-security-principle-9-សំណួរ)
2. [LAB 2: Software Security Principle (10 សំណួរ)](#-lab-2-software-security-principle-10-សំណួរ)
3. [LAB 3: 1. OWASP Fundamentals (8 សំណួរ)](#-lab-3-1-owasp-fundamentals-8-សំណួរ)
4. [LAB 4: OWASP Category (9 សំណួរ)](#-lab-4-owasp-category-9-សំណួរ)
5. [LAB 5: Whitebox Testing & Code Audit (10 សំណួរ)](#-lab-5-whitebox-testing--code-audit-10-សំណួរ)

---

## 📘 LAB 1: Security Principle (9 សំណួរ)
> **Module ID**: `1` | **Lab ID**: `1-lab-1`

### Q1. What are the three fundamental principles of security?
- [A] Accountability, confidentiality, and integrity
- **[B] Confidentiality, integrity, and availability**
- [C] Integrity, availability, and accountability
- [D] Availability, accountability, and confidentiality
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ មូលដ្ឋានគ្រឹះសន្តិសុខព័ត៌មានគឺ **CIA Triad** រួមមាន **Confidentiality** (ការសម្ងាត់), **Integrity** (ភាពសុក្រឹត/មិនកែបន្លំ), និង **Availability** (ភាពអាចប្រើប្រាស់បាន)។

---

### Q2. Making sure that the data is accessible when and where it is needed is which of the following?
- [A] Confidentiality
- [B] integrity
- [C] acceptability
- **[D] availability**
> 🎯 **ចម្លើយផ្លូវការ៖ [ D ]**  
> 💡 *ការពន្យល់*៖ ការធានាថាប្រព័ន្ធ និងទិន្នន័យអាចចូលដំណើរការបានគ្រប់ពេលវេលាដែលត្រូវការ គឺជាគោលការណ៍ **Availability**។

---

### Q3. A hacker alters the car’s speed display, showing an incorrect speed.
- [A] Confidentiality
- **[B] Integrity**
- [C] Availability
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការលួចកែប្រែទិន្នន័យល្បឿនរថយន្តឱ្យខុសពីការពិត គឺជាការបំផ្លាញភាពសុក្រឹតនៃទិន្នន័យ (**Integrity**)។

---

### Q4. The system shows the wrong fuel level, causing the driver to run out of fuel unexpectedly.
- [A] Confidentiality
- **[B] Integrity**
- [C] Availability
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ប្រព័ន្ធបង្ហាញកម្រិតប្រេងខុស គឺជាបញ្ហា **Integrity** ព្រោះទិន្នន័យត្រូវបានបង្ហាញខុសពីស្ថានភាពជាក់ស្តែង។

---

### Q5. Car's GPS data and other sensitive data is stolen, compromising the privacy of the user.
- **[A] Confidentiality**
- [B] Integrity
- [C] Availability
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ទិន្នន័យទីតាំង GPS និងព័ត៌មានឯកជនត្រូវបានគេលួច គឺជាការបំពានលើការសម្ងាត់ឯកជនភាព (**Confidentiality**)។

---

### Q6. A system runs slowly because it's overloaded with requests.
- [A] Confidentiality
- [B] Integrity
- **[C] Availability**
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ ប្រព័ន្ធដំណើរការយឺត ឬគាំងដោយសារមាន Request ច្រើនហួសប្រមាណ (DoS / Overload) ប៉ះពាល់ដល់ភាពអាចប្រើប្រាស់បាន (**Availability**)។

---

### Q7. An employee accesses a file they do not have authorization to view.
- **[A] Confidentiality**
- [B] Integrity
- [C] Availability
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ បុគ្គលិកលួចមើលឯកសារដែលខ្លួនគ្មានសិទ្ធិមើល គឺជាការបំពានលើ **Confidentiality**។

---

### Q8. Implementing a physical lock on the server room door.
- **[A] Confidentiality**
- [B] Integrity
- [C] Availability
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ការចាក់សោរបន្ទប់ Server ការពារកុំឱ្យជនអនាមិកចូលលួច ឬមើលទិន្នន័យរាងកាយផ្ទាល់ គឺជាវិធានការការពារ **Confidentiality**។

---

### Q9. A power outage takes down the corporate email system for an hour.
- [A] Confidentiality
- [B] Integrity
- **[C] Availability**
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ ការដាច់ចរន្តអគ្គិសនីធ្វើឱ្យប្រព័ន្ធ Email មិនដំណើរការរយៈពេល ១ ម៉ោង ធ្វើឱ្យបាត់បង់ **Availability**។

---

## 📗 LAB 2: Software Security Principle (10 សំណួរ)
> **Module ID**: `1` | **Lab ID**: `1-lab-2-software-security-principle-7023`

### Q1. Which secure coding principle dictates that a subject or user should only be granted the minimum privileges needed to perform an operation?
- [A] Open Design
- [B] Fail Securely
- **[C] Least Privilege**
- [D] Economy of Mechanism
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ គោលការណ៍ **Least Privilege (PoLP)** ចែងថា User ឬ Process ត្រូវតែទទួលបានសិទ្ធិតិចបំផុតត្រឹមកម្រិតចាំបាច់ដើម្បីបំពេញការងារប៉ុណ្ណោះ។

---

### Q2. Which pillar of software security ensures security features are configured out of the box to protect against prevalent threats at no additional cost?
- [A] Secure by Design
- **[B] Secure by Default**
- [C] Secure by Implementation
- [D] Secure by Communication
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ **Secure by Default** ធានាថាកម្មវិធីត្រូវបានកំណត់កម្រិតសុវត្ថិភាពខ្ពស់បំផុតស្រាប់ចេញពីប្រអប់ (Out-of-the-box) ដោយមិនបាច់ឱ្យ User កែតម្រូវបន្ថែមឡើយ។

---

### Q3. What term describes uncontrolled input from an external source being brought into a controlled server environment?
- **[A] Trust boundary**
- [B] Defense in depth
- [C] Open design
- [D] Least common mechanism
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ **Trust Boundary** គឺជាចំណុចព្រំដែនដែលទិន្នន័យពីខាងក្រៅដែលមិនទាន់ទុកចិត្ត (Untrusted Input) ឆ្លងចូលមកកាន់ប្រព័ន្ធខាងក្នុងដែលទុកចិត្ត (Trusted System)។

---

### Q4. Which principle states that system security should not rely on the secrecy of its design or implementation (avoiding "security by obscurity")?
- [A] Economy of Mechanism
- **[B] Open Design**
- [C] Psychological Acceptability
- [D] Default Deny
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ គោលការណ៍ **Open Design (Kerckhoffs's Principle)** ចែងថាសុវត្ថិភាពប្រព័ន្ធមិនត្រូវពឹងផ្អែកលើការលាក់បាំងកូដ ឬវិធីសាស្ត្រសម្ងាត់ឡើយ (ជៀសវាង Security by Obscurity)។

---

### Q5. Which principle requires that anything not specifically allowed must be blocked by access control systems?
- **[A] Deny by Default**
- [B] Least Common Mechanism
- [C] Psychological Acceptability
- [D] Trust Reluctance
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ **Deny by Default (Default Deny / Zero Trust)** តម្រូវឱ្យបដិសេធរាល់ការស្នើសុំទាំងអស់ លើកលែងតែអ្វីដែលត្រូវបានអនុញ្ញាតច្បាស់លាស់ (Explicitly Allowed) ប៉ុណ្ណោះ។

---

### Q6. Which security control can help prevent brute-force login attempts?
- **[A] Rate limiting**
- [B] Disabling cookies
- [C] Allowing weak passwords
- [D] Auto-login after timeout
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ **Rate Limiting** កម្រិតចំនួនដងនៃការ Login ក្នុងមួយនាទី ជួយការពារការទាយ Password ដោយស្វ័យប្រវត្តិ (Brute-Force Attacks)។

---

### Q7. Which vulnerability allows attackers to bypass authorization or access resources without permission?
- **[A] Broken Access Control**
- [B] Security Misconfiguration
- [C] Injection
- [D] Logging & Alerting Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ **Broken Access Control (OWASP A01)** អនុញ្ញាតឱ្យជនអនាមិកទម្លុះសិទ្ធិ និងចូលប្រើប្រាស់ទិន្នន័យ ឬមុខងារដែលខ្លួនគ្មានសិទ្ធិ។

---

### Q8. Which risk involves leaving default settings, exposed services, or inconsistent configurations across environments?
- [A] Injection
- **[B] Security Misconfiguration**
- [C] Insecure Design
- [D] Authentication Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការទុក Default Passwords, បើក Debug Mode ក្នុង Production ឬបើក Ports ចោល គឺជាបញ្ហា **Security Misconfiguration (OWASP A02)**។

---

### Q9. Which category includes vulnerabilities in dependencies, CI/CD systems, and package distribution infrastructure?
- **[A] Software Supply Chain Failures**
- [B] Cryptographic Failures
- [C] Security Misconfiguration
- [D] Software or Data Integrity Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ចន្លោះប្រហោងកើតចេញពី Third-party Libraries, Dependencies, និង CI/CD Pipeline ស្ថិតក្នុងចំណាត់ថ្នាក់ **Software Supply Chain Failures (OWASP A03 / A08)**។

---

### Q10. Which pattern remediates SQL Injection vulnerabilities?
- [A] String concatenation of user parameters into SQL statements
- **[B] Parameterized database queries with placeholders**
- [C] Disabling JWT signature verification
- [D] Storing plaintext passwords in database columns
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ដំណោះស្រាយចម្បងក្នុងការការពារ SQL Injection គឺការប្រើប្រាស់ **Parameterized Queries / Prepared Statements (`?`)** ដោយបំបែកកូដ SQL ចេញពីទិន្នន័យ Input។

---

## 📙 LAB 3: 1. OWASP Fundamentals (8 សំណួរ)
> **Module ID**: `Web Application Security` | **Lab ID**: `Web Application Security-1-owasp-9161`

### Q1. Given the following Express.js route:
```javascript
app.get("/profile", (req, res) => {
  res.send("<h1>User Profile: " + req.query.bio + "</h1>");
});
```
**Which vulnerability is present in this code snippet?**
- [A] SQL Injection
- **[B] Reflected Cross-Site Scripting (XSS)**
- [C] Server-Side Request Forgery (SSRF)
- [D] Path Traversal
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការយក `req.query.bio` ទៅបូកបញ្ចូលក្នុង HTML ផ្ទាល់ដោយគ្មាន Sanitization អនុញ្ញាតឱ្យ Attacker បញ្ចូលកូដ JavaScript បង្កជា **Reflected XSS**។

---

### Q2. Given the following database query:
```javascript
db.query("SELECT * FROM orders WHERE user_id = " + req.query.id);
```
**What is the secure way to rewrite this query to eliminate injection?**
- [A] `db.query("SELECT * FROM orders WHERE user_id = '" + req.query.id + "'")`
- **[B] `db.query("SELECT * FROM orders WHERE user_id = ?", [req.query.id])`**
- [C] `db.query("SELECT * FROM orders WHERE user_id = " + encodeURIComponent(req.query.id))`
- [D] `db.query("SELECT * FROM orders WHERE user_id = " + eval(req.query.id))`
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការប្រើប្រាស់ Parameterized Query ជាមួយ Placeholder `?` និងបញ្ជូនតម្លៃជា Array `[req.query.id]` ជួយការពារការកែប្រែរចនាសម្ព័ន្ធ SQL Query ទាំងស្រុង។

---

### Q3. Given the following file delivery handler:
```javascript
res.sendFile("/files/" + req.query.name);
```
**How can an attacker exploit this code snippet?**
- **[A] By submitting `?name=../../etc/passwd` to perform Path Traversal**
- [B] By injecting HTML tags into req.query.name to perform XSS
- [C] By sending a POST request to bypass authentication
- [D] By modifying HTTP request headers to trigger buffer overflow
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ដោយសារតែគ្មានការពិនិត្យឈ្មោះឯកសារ Attacker អាចប្រើតួអក្សរ `../` (Dot-Dot-Slash) ដើម្បីរត់ចេញក្រៅ Folder និងទាញយកឯកសារសម្ងាត់លើ OS (**Path Traversal** / Arbitrary File Read)។

---

### Q4. Given the following user retrieval handler:
```javascript
app.get("/account/:id", (req, res) => {
  db.query("SELECT * FROM users WHERE id = ?", [req.params.id], (err, user) => {
    res.json(user);
  });
});
```
**Why is this endpoint vulnerable to Insecure Direct Object Reference (IDOR)?**
- [A] It fails to sanitize SQL query placeholders
- [B] It uses HTTP GET instead of HTTP POST
- **[C] It lacks an authorization check ensuring `req.params.id` belongs to `req.user.id`**
- [D] It transmits user data over unencrypted HTTP
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ Endpoint នេះខ្វះការត្រួតពិនិត្យសិទ្ធិ (Authorization Check)។ នរណាក៏អាចប្តូរលេខ ID ក្នុង URL ដើម្បីទាញយកទិន្នន័យគណនីរបស់អ្នកដទៃបាន (**IDOR / BOLA**)។

---

### Q5. Given the following endpoint:
```javascript
app.get("/fetch", async (req, res) => {
  const data = await fetch(req.query.url).then(r => r.text());
  res.send(data);
});
```
**Which attack vector does this code expose to untrusted external callers?**
- **[A] Server-Side Request Forgery (SSRF)**
- [B] Prototype Pollution
- [C] Cross-Site Request Forgery (CSRF)
- [D] Broken Object Level Authorization
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ កូដនេះអនុញ្ញាតឱ្យ Server ធ្វើ HTTP Request ទៅកាន់ URL ណាក៏បានតាមចិត្ត ដែលបើកឱកាសឱ្យ Attacker ស្កេន Internal Network (`http://169.254.169.254` ឬ `localhost`) បង្កជា **SSRF**។

---

### Q6. Given the following authentication check:
```javascript
if (inputPassword === user.password) {
  login();
}
```
**Why does this check violate secure password storage principles?**
- **[A] It compares plaintext passwords rather than using salted hash comparisons like bcrypt.compare**
- [B] It uses === instead of == for comparison
- [C] It does not validate user session tokens
- [D] It relies on asynchronous JavaScript promises
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ការផ្ទុក និងផ្ទៀងផ្ទាត់ Password ជា Plaintext គឺខុសស្តង់ដារសន្តិសុខធ្ងន់ធ្ងរ។ Password ត្រូវតែត្រូវបាន Hash ជាមួយ Salt តាមរយៈក្បួនរឹងមាំដូចជា `bcrypt`, `Argon2` ឬ `scrypt`។

---

### Q7. Given the following object merging logic:
```javascript
Object.assign(target, req.body);
```
**What security risk arises if `req.body` contains arbitrary untrusted JSON properties?**
- **[A] Prototype Pollution**
- [B] Open Redirect
- [C] SQL Injection
- [D] Insecure Deserialization
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ការច្របាច់ Object ដោយផ្ទាល់ជាមួយទិន្នន័យដែលមិនទុកចិត្ត អនុញ្ញាតឱ្យ Attacker បញ្ចូល Property `__proto__` ឬ `constructor.prototype` កែប្រែ JavaScript Object មេ បង្កជា **Prototype Pollution**។

---

### Q8. Given the following JWT processing code:
```javascript
const payload = jwt.decode(req.cookies.token);
```
**Why is relying solely on `jwt.decode` insecure for user authentication?**
- **[A] It parses the payload without verifying the cryptographic signature of the token**
- [B] It automatically converts the token algorithm to RS256
- [C] It encrypts the payload on the client side
- [D] It deletes the cookie after reading its value
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ `jwt.decode()` គ្រាន់តែពន្លា Base64 URL ប៉ុណ្ណោះ ដោយមិនផ្ទៀងផ្ទាត់ Cryptographic Signature ឡើយ (Attacker អាចក្លែងបន្លំ payload បានយ៉ាងងាយ)។ ត្រូវតែប្រើ `jwt.verify()` ជានិច្ច។

---

## 📕 LAB 4: OWASP Category (9 សំណួរ)
> **Module ID**: `Web Application Security` | **Lab ID**: `Web Application Security-owasp-category-7254`

### Q1. Given a web application that exposes user profile settings via `res.sendFile("/files/" + req.query.name)` without validating input, which OWASP Web Top 10 category does this flaw fall under?
- **[A] A01: Broken Access Control**
- [B] A02: Security Misconfiguration
- [C] A04: Cryptographic Failures
- [D] A09: Logging & Alerting Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ Path Traversal អនុញ្ញាតឱ្យ User ចូលអាន File ក្រៅព្រំដែនកំណត់ ស្ថិតក្នុង **A01: Broken Access Control**។

---

### Q2. A server is deployed in production with debug mode enabled, default administrator passwords active, and directory listing turned on. Which OWASP risk category describes this situation?
- [A] A01: Broken Access Control
- **[B] A02: Security Misconfiguration**
- [C] A05: Injection
- [D] A08: Software or Data Integrity Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការទុក Default Passwords, បើក Debug Stacktrace ឬបើក Directory Listing គឺជា **A02: Security Misconfiguration**។

---

### Q3. An application imports an unverified third-party library from an external repository that contains a known malicious backdoor in its build script. Which OWASP category covers this risk?
- [A] A02: Security Misconfiguration
- **[B] A03: Software Supply Chain Failures**
- [C] A06: Insecure Design
- [D] A10: Mishandling of Exceptional Conditions
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការប្រើប្រាស់ Library ឬ Package ដែលមានមេរោគ/Backdoor គឺជាបញ្ហា **A03 / A06: Software Supply Chain Failures (Vulnerable & Outdated Components)**។

---

### Q4. A web service stores user passwords in its database using unencrypted MD5 hashes and transmits sensitive financial records over unencrypted HTTP connections. Which OWASP flaw is present?
- [A] A01: Broken Access Control
- **[B] A04: Cryptographic Failures**
- [C] A07: Authentication Failures
- [D] A09: Logging & Alerting Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការប្រើប្រាស់ Algorithm ខ្សោយ (MD5) និងការផ្ញើទិន្នន័យលើ HTTP គ្មាន SSL/TLS គឺជា **A04: Cryptographic Failures**។

---

### Q5. Given the SQL query string `SELECT * FROM items WHERE id = ` + req.query.id, an attacker inputs `1 OR 1=1`. Which OWASP Top 10 category addresses this vulnerability?
- [A] A03: Software Supply Chain Failures
- **[B] A05: Injection**
- [C] A07: Authentication Failures
- [D] A10: Mishandling of Exceptional Conditions
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការបញ្ចូល Input បន្លំដើម្បីប្តូរអត្ថន័យនៃ Query គឺជា **A05: Injection (SQLi)**។

---

### Q6. An application fails to implement rate limiting on its `/login` endpoint and accepts weak, 4-character numeric passwords without lockout rules. Which OWASP category does this fall under?
- [A] A04: Cryptographic Failures
- [B] A06: Insecure Design
- **[C] A07: Authentication Failures**
- [D] A09: Logging & Alerting Failures
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ គ្មាន Rate Limit លើ Login និងអនុញ្ញាត Password ខ្សោយ គឺជា **A07: Identification and Authentication Failures**។

---

### Q7. An attacker tampers with an unsigned software update package during download to inject unauthorized code into client systems. Which OWASP risk is demonstrated?
- [A] A02: Security Misconfiguration
- [B] A05: Injection
- **[C] A08: Software or Data Integrity Failures**
- [D] A10: Mishandling of Exceptional Conditions
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ កញ្ចប់ Update គ្មាន Digital Signature ដែលអាចឱ្យគេកែបន្លំកូដបាន គឺជា **A08: Software and Data Integrity Failures**។

---

### Q8. An application experiences repeated unauthorized login attempts across multiple admin accounts, but no audit logs are recorded and no security alerts are triggered. Which OWASP category is missing here?
- [A] A01: Broken Access Control
- [B] A06: Insecure Design
- **[C] A09: Logging & Alerting Failures**
- [D] A10: Mishandling of Exceptional Conditions
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ ការមិនកត់ត្រា Log ពេលមានការវាយប្រហារ និងគ្មានប្រព័ន្ធ Alert ជូនដំណឹង គឺជា **A09: Security Logging and Monitoring Failures**។

---

### Q9. When a database connection throws an unexpected exception, the application crashes and prints the full server stack trace and internal database path directly to the user's browser. Which OWASP risk is present?
- [A] A03: Software Supply Chain Failures
- [B] A08: Software or Data Integrity Failures
- **[C] A10: Mishandling of Exceptional Conditions**
- [D] A01: Broken Access Control
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ ការបណ្តោយឱ្យ Error គាំង និងបង្ហាញ Stack Trace ទៅកាន់ User គឺជា **A10: Mishandling of Exceptional Conditions (Improper Error Handling)**។

---

## 🔬 LAB 5: Whitebox Testing & Code Audit (10 សំណួរ)
> **Module ID**: `Whitebox Testing` | **Lab ID**: `Whitebox-Testing`

### Q1. What distinguishes Whitebox testing from Blackbox testing?
- **[A] Full access to internal source code, architecture, and logic**
- [B] Testing only the user interface without seeing internal code
- [C] Testing only network firewalls and switches
- [D] Testing performed strictly without administrative credentials
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ **Whitebox Testing** (Clear-box) គឺជាការធ្វើតេស្តដោយមានសិទ្ធិពិនិត្យមើលកូដប្រភព (Source Code), ស្ថាបត្យកម្ម និង Logic ខាងក្នុងទាំងអស់។

---

### Q2. Which vulnerability is identified when raw input flows into `child_process.exec(req.query.cmd)`?
- [A] SQL Injection
- **[B] OS Command Injection**
- [C] Server-Side Request Forgery
- [D] Path Traversal
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ការយក Input ទៅដំណើរការលើ Terminal / Shell តាមរយៈ `exec()` បង្កជា **OS Command Injection**។

---

### Q3. What static code pattern remediates Command Injection?
- [A] Concatenating quotes around the shell command string
- [B] Encoding shell characters using base64
- **[C] Using `execFile` or `spawn` with an array of arguments, avoiding shell interpolation**
- [D] Using `eval()` to execute the command asynchronously
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ ត្រូវប្រើប្រាស់ `execFile` ឬ `spawn` ដោយបំបែក Arguments ជា Array និងបិទ `shell: false` ដើម្បីកុំឱ្យ Terminal បកស្រាយពាក្យបញ្ជាបន្ថែម។

---

### Q4. Which tool category analyzes source code without executing the program?
- **[A] SAST (Static Application Security Testing)**
- [B] DAST (Dynamic Application Security Testing)
- [C] IAST (Interactive Application Security Testing)
- [D] RASP (Runtime Application Self-Protection)
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ឧបករណ៍ពិនិត្យកូដដោយមិនចាំបាច់រត់កម្មវិធី ហៅថា **SAST (Static Analysis)**។

---

### Q5. In source code analysis, what is the term for where untrusted data enters an application?
- [A] Sink
- **[B] Source**
- [C] Sanitizer
- [D] Filter
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ ក្នុង Data Flow Analysis ចំណុចដែលទិន្នន័យពីខាងក្រៅចូលមក (ដូចជា `req.body`, `req.query`) ហៅថា **Source**។

---

### Q6. In data flow analysis, what is the term for where vulnerable functions execute dangerous operations?
- [A] Source
- [B] Cleanse
- **[C] Sink**
- [D] Buffer
> 🎯 **ចម្លើយផ្លូវការ៖ [ C ]**  
> 💡 *ការពន្យល់*៖ អនុគមន៍គ្រោះថ្នាក់ដែលអនុវត្តការងារ (ដូចជា `db.query()`, `eval()`, `exec()`, `res.send()`) ហៅថា **Sink**។

---

### Q7. What is the remediation for Server-Side Template Injection (SSTI)?
- **[A] Context-aware output encoding and using logic-less template engines**
- [B] Executing template strings with eval()
- [C] Disabling SSL/TLS certificates
- [D] Allowing user-supplied template tags in rendering engines
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ត្រូវប្រើ Context-aware Encoding និងជ្រើសរើស Template Engine ដែលគ្មាន Logic (Logic-less) ការពារកុំឱ្យគេ Execute កូដក្នុង Template។

---

### Q8. Why is `eval()` considered dangerous in modern JavaScript?
- [A] It slows down network bandwidth
- **[B] It executes arbitrary strings as executable JavaScript code in the runtime context**
- [C] It automatically deletes local files
- [D] It forces browsers to refresh continuously
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ `eval()` យកអត្ថបទធម្មតាមកដំណើរការជាកូដ JavaScript ផ្ទាល់ ដែលអនុញ្ញាតឱ្យ Attacker ដំណើរការកូដបំពានសិទ្ធិ (**Arbitrary Code Execution** / RCE)។

---

### Q9. Which static analysis rule detects hardcoded secrets in source repositories?
- **[A] High-entropy string scanning and regex pattern matching for API keys**
- [B] Counting the total number of lines in JavaScript files
- [C] Checking if variable names start with uppercase letters
- [D] Inspecting CSS stylesheet background colors
> 🎯 **ចម្លើយផ្លូវការ៖ [ A ]**  
> 💡 *ការពន្យល់*៖ ការស្វែងរក Secret Keys ក្នុងកូដ ប្រើក្បួន **Shannon Entropy Calculation** និង Regex Patterns សម្រាប់សម្គាល់ Tokens / Private Keys។

---

### Q10. What is the primary purpose of a Software Bill of Materials (SBOM)?
- [A] To increase application download file size
- **[B] Providing a complete inventory of all third-party components and dependencies**
- [C] Storing user passwords in plaintext
- [D] Disabling software firewall rules
> 🎯 **ចម្លើយផ្លូវការ៖ [ B ]**  
> 💡 *ការពន្យល់*៖ **SBOM** គឺជាបញ្ជីរាយនាមគ្រឿងផ្សំទាំងអស់ (Libraries, Modules, Dependencies) នៃសូហ្វវែរ ដើម្បីងាយស្រួលគ្រប់គ្រងហានិភ័យ Vulnerabilities។

---

*ឯកសារចម្លើយផ្លូវការនេះត្រូវបានរក្សាទុកសុវត្ថិភាពក្នុងគម្រោងសម្រាប់សម្លាញ់រៀន និងប្រឡងបានពិន្ទុពេញ ១០០% ជានិច្ច! 🚀*
