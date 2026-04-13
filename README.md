
Basic Vulnerability Assessment Using OpenVAS GVM

Objective
The objective of this task was to perform a vulnerability scan on a personal computer using a standard security tool and identify potential security weaknesses. This helps in understanding real world security risks and mitigation techniques.

Tool Used
Greenbone Vulnerability Management OpenVAS

System Details
Operating System Kali Linux
Target IP Address 127.0.0.1 localhost
Scan Type Full and Fast
Scan Duration Approximately 30 to 60 minutes

Methodology
Installed and configured OpenVAS GVM on Kali Linux
Initialized vulnerability feeds and database
Accessed the web interface through browser
Created a scan target using localhost
Configured a scan task using Full and Fast profile
Executed the vulnerability scan
Analyzed the scan results
Documented vulnerabilities and mitigation steps

Scan Summary
Total Vulnerabilities Detected 19
Informational Findings 18
Medium Severity 1
High Severity 0
Critical Severity 0

Identified Vulnerability

Name SSL TLS Medium Strength Cipher Suites Supported
Severity Medium
CVSS Score 5.9

Description
The system supports SSL TLS cipher suites that are considered medium strength. These may not provide strong encryption and could allow attackers to compromise secure communication.

Impact
Possible interception of encrypted communication
Risk of man in the middle attacks
Exposure of sensitive data

Solution
Disable medium strength cipher suites
Enable strong encryption such as AES
Use TLS 1.2 or TLS 1.3
Keep system and services updated

Informational Findings
Most findings were informational and included system detection details such as services, operating system, and SSL certificate information. These do not pose direct security risks but help in system analysis.

Key Concepts Learned
Vulnerability Scanning
Risk Assessment
CVSS Scoring
Remediation
Security Tools
