FTP Cracker 
A multi-threaded, GUI-based penetration testing tool designed to audit File Transfer Protocol (FTP) servers for weak authentication mechanisms and misconfigurations.

Project Overview:
  FTP serves as a critical infrastructure component in many legacy systems. However, it transmits credentials in cleartext and is often susceptible to brute-force attacks or anonymous login misconfigurations.
  This tool automates the security assessment of FTP servers by:
    1. Scanning for "Anonymous" login vulnerabilities.
    2. Auditing password strength using dictionary attacks.
    3.Logging all interactions for compliance reporting.
    
Key Features: 
  Dark Mode GUI: A professional dashboard designed for reduced eye strain during long audit sessions.
  Multi-Threading Engine: Utilizes concurrent.futures.ThreadPoolExecutor to run 10+ concurrent connection attempts, significantly optimizing audit speed.
  Live Telemetry: Real-time dashboard counters for attempts, failures, and successful breaches.
  Proxy Support: Integrated PySocks support for SOCKS5 proxy rotation and IP evasion.
  Audit Logging: Automatically generates ftp_audit_log.csv with timestamped event data.
  
Technology Stack
  Language: Python 3.x
  Interface: Tkinter (Standard Python GUI)
  Networking: ftplib, socket
  Concurrency: threading, concurrent.futures
  External Libs: PySocks (for proxy routing)
  
Installation & Usage:
  1. Clone the Repositorygit clone [https://github.com/yashdhoble/-InLighnX_FTP_Cracker.git]
      cd Advanced-FTP-Auditor
  2. Install Dependencies:
    pip install -r requirements.txt
  3. Run the Application
    python ftp_cracker.py
  4. Operation:
    Target IP: Enter the IP address of the target server (e.g., a local VM).
    Username: Enter the target username (e.g., admin or testuser).
    Wordlist: Select your password dictionary (sample included in data/wordlist.txt).
    Start: Click "Initiate Attack" to begin the audit.

Reporting:
  The tool automatically generates artifacts for analysis:
    ftp_audit_log.csv: Detailed breakdown of every connection attempt and server response code.
    hacked_credentials.txt: A secure save file for recovered credentials.
    
Legal Disclaimer:
  FOR EDUCATIONAL USE ONLY.This software is developed for educational purposes and authorized security testing only. 
  The author assumes no responsibility for any misuse of this tool.Do not use this tool against systems you do not own or have explicit permission to test.
  Unauthorized access to computer systems is illegal.
  
Developed by Yash Dhoble
