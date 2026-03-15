# My-Assignment-
Vulnerability check 
1) Introduction

Cybersecurity is essential for protecting computer systems, networks, and sensitive information from unauthorized access and attacks. Organizations regularly perform vulnerability assessments to identify weaknesses in their systems before attackers exploit them. One of the common tools used for web application security testing is OWASP ZAP.

This report demonstrates a vulnerability scan performed on a demo website and analyzes a phishing attack scenario to identify indicators of compromise.


---

 Vulnerability Scanning

 Tool Used

The scanning was performed using OWASP ZAP.
It is an open-source security testing tool designed to find vulnerabilities in web applications.


---

Target Website

The demo website used for the scan was:

http://testphp.vulnweb.com

This website is intentionally vulnerable and used for learning and security testing.


---

 Scanning Procedure

The following steps were followed:

1. I installed and launched OWASP ZAP.


2. I Selected Quick Start from the dashboard.


3. I Entered the target website URL.


4. I Started an automated vulnerability scan.


5. Allowed the scanner to crawl the website and analyze possible vulnerabilities.



The tool automatically checks for common security issues in the web application.


---

 Scan Results

The scan detected several vulnerabilities including:

 Cross-Site Scripting (XSS)

Risk Level: Medium

This vulnerability allows attackers to inject malicious scripts into web pages that other users view.

Impact

Attackers may steal user session cookies.

Users may be redirected to malicious websites.



---

 SQL Injection

Risk Level: High

SQL Injection occurs when attackers manipulate database queries through user input fields.

Impact

Attackers could access or modify database information.

Sensitive data such as usernames and passwords could be exposed.



---

 Missing Security Headers

Risk Level: Low

Security headers such as Content Security Policy and X-Frame-Options were not properly configured.

Impact

Increases the risk of clickjacking and script injection attacks.



---

Recommendations

To improve security, the following measures should be implemented:

Proper input validation and sanitization.

Use prepared SQL statements to prevent SQL injection.

Implement secure HTTP headers.

Regular vulnerability scanning and security updates.


2) Phishing Attack Scenario Analysis

Scenario Description

A company employee receives an email claiming to be from the IT department requesting an urgent password reset. The email contains a link directing the user to a fake login page designed to steal credentials.


---

 Indicators of Compromise (IoC)

 Suspicious Email Address

The sender's email address appears similar to the official company email but contains slight differences.

Example:
support@company-security.com instead of support@company.com


---

 Urgent or Threatening Language

Phishing emails often pressure users to act quickly.

Example: “Your account will be suspended if you do not update your password immediately.”


---

Suspicious Links

The link in the email redirects to a fake login page designed to capture usernames and passwords.


---

Poor Grammar and Spelling

Phishing emails often contain grammatical errors or unusual sentence structures.


---

 Unexpected Attachments

Attachments may contain malware that installs malicious software on the victim's computer.


---

 Potential Impact

If the user enters their login details:

Attackers gain access to the user account.

Sensitive company information may be stolen.

Attackers may spread malware or ransomware within the network.



---

Prevention Measures

Organizations can reduce phishing risks by implementing:

Employee cybersecurity awareness training

Email filtering systems

Multi-factor authentication (MFA)

Verification of suspicious emails

Reporting phishing attempts to IT security teams
