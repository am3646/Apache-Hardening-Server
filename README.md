# Apache Web Server Security Hardening Project  


##  Overview  

This project simulates a real-world **web server security hardening process** on an Apache web server running in an Ubuntu virtual machine.  
The goal was to identify vulnerabilities, apply configuration-level mitigations, and verify improvements using industry-standard scanning tools.  

---

##  Objectives  

- Identify common web server misconfigurations and exposures  
- Apply OWASP-aligned hardening measures  
- Validate improvements using pre/post scans  
- Document the process for professional security portfolios  

---

## 

| Tool / Component | Purpose |
|------------------|----------|
| **Apache2** | Web server for hosting test environment |
| **Nmap** | Network scanning and service version detection |
| **Nikto** | Web vulnerability scanning |
| **Curl** | Header inspection |
| **Ubuntu (VirtualBox)** | Isolated VM lab setup |
| **Git & GitHub** | Version control and documentation |

---

##Methods 

1. **Baseline Scanning**
   - Ran `Nmap`, `Nikto`, and `curl -I` to identify security gaps
   - Collected “before hardening” scan data

2. **Server Hardening**
   - Disabled directory listing and unnecessary Apache modules  
   - Hid server version and signature information  
   - Implemented modern security headers:  
     - `X-Frame-Options`, `X-Content-Type-Options`,  
       `Content-Security-Policy`, `Strict-Transport-Security`, `Referrer-Policy`  
   - Created `.htaccess` rules to restrict access  

3. **Post-Hardening Scanning
   - Re-used  all tools and rescanned  (`Nmap`, `Nikto`, `curl`)  
   - Compared pre- and post-hardening results  

---

#Results

| Security Measure | Before | After |
|------------------|---------|--------|
| Directory Listing |  Enabled |  Disabled |
| Server Info Exposed |  Apache/2.4.x (Ubuntu) |  Hidden |
| Security Headers Present | None |  5 Implemented |
| Vulnerability Findings |  Multiple |Reduced/Resolved |

The post-hardening scans confirmed successful mitigation of common OWASP Top 10 misconfigurations.

