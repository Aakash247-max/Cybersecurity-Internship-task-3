# Task 3: Vulnerability Scan on Local System using OpenVAS

## 📌 Introduction
This task involved performing a **vulnerability scan** on my local system using **OpenVAS (Open Vulnerability Assessment System)**.  
The goal was to identify potential weaknesses, outdated components, and misconfigurations that could put the system at risk.  

---

## ⚙️ Steps Performed
- Installed and set up OpenVAS on the local system.  
- Updated the vulnerability feeds to include the latest checks.  
- Accessed the **Greenbone Security Assistant (GSA)** web interface.  
- Configured a new scan target pointing to `localhost`.  
- Ran a **full vulnerability scan** on the system.  
- Reviewed the generated report and analyzed vulnerabilities by severity.  
- Documented key findings and possible mitigations.  

---

## 📊 Sample Findings
| Vulnerability              | Severity | Recommended Fix                                    |
|-----------------------------|----------|--------------------------------------------------|
| Outdated OpenSSH version    | High     | Update to the latest stable OpenSSH release.      |
| Weak SSL/TLS configuration  | Medium   | Disable weak ciphers and enforce TLS 1.2/1.3.     |
| Unnecessary open ports      | Low      | Restrict or close unused ports via firewall rules.|

---

## 🧠 Learnings
- Gained hands-on experience with setting up and using OpenVAS.  
- Learned how vulnerability reports categorize issues as **High, Medium, Low**.  
- Understood the importance of **patch management** and secure configurations.  
- Learned how to prioritize vulnerabilities and apply fixes accordingly.  
- Realized the importance of **regular vulnerability scans** to maintain system security.  

---

## ✅ Conclusion
Running OpenVAS provided valuable practical knowledge of vulnerability scanning and management.  
It showed how automated tools can detect real risks and guide security improvements, reinforcing the need for **proactive security practices**.  
