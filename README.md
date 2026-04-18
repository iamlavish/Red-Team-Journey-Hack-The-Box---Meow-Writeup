# Red-Team-Journey-Hack-The-Box---Meow-Writeup
This repository serves as a technical log of my Red Team and penetration testing journey. It documents my methodology, the tools utilized, and the logic behind identifying and exploiting vulnerabilities in controlled environments. This specific entry covers the "Meow" machine from Hack The Box, focusing on the fundamentals of network enumeration and identifying critical misconfigurations.

Target Information
Machine Name: Meow (HTB Starting Point)
Target IP: 10.129.117.30
Difficulty: Very Easy
OS: Linux

1. Enumeration Methodology
The primary step in any security evaluation is Enumeration. This consists of documenting the current state of the target to learn as much as possible about its attack surface.

Tools & Commands Used:
Ping: Used to verify connectivity via ICMP echo requests.
bash
ping 10.129.117.30
Nmap (Network Mapper): The core tool for finding open ports and identifying services.

-sV: Service version detection (determines the name and version of the service).
-Pn: Skips the host discovery phase (useful if ICMP is blocked).
-p-: Scans all 65,535 TCP ports to ensure no non-standard services are missed.
-T4: Increases the speed of the scan for efficiency.
Standard Scan Execution:

bash
"sudo nmap -sV 10.129.117.30"
"sudo nmap -sV -Pn -T4 10.129.117.30"

2. Findings & Discovery

The scan identified an open port on the target:
Port: 23/TCP
Service: Telnet
Technical Observation: Telnet is a legacy protocol used for remote command-line access. Unlike SSH, Telnet transmits all data—including credentials—in plain text. This makes it highly insecure and susceptible to packet sniffing and Man-in-the-Middle (MITM) attacks.

4. Exploitation (Authentication Bypass)
In many misconfigured environments, administrative accounts are left with default or no passwords. I tested common administrative usernames to check for weak authentication.
example:
admin
administrator
root

Steps Taken:
Initiated Connection:
bash
"telnet 10.129.117.30"

Authentication Attempt: When prompted for a login, I entered the username root.
Result: The system granted immediate access to the root shell without prompting for a password.

4. Post-Exploitation & Flag Capture
Once I secured a root shell, I performed basic post-exploitation to locate the proof of compromise (the flag).

List Files:
bash

"ls"
Read Flag:
bash

"cat flag.txt"
Result: [Flag Captured Successfully]

5. Security Analysis & Remediation

The "Why":
This machine was vulnerable due to a critical misconfiguration. The Telnet service was configured to allow the root user to log in without a password.

Remediation Recommendations:
Disable Insecure Protocols: Replace Telnet with SSH (Secure Shell), which encrypts all traffic.
Enforce Strong Authentication: Ensure all system accounts, especially root, are protected by strong, unique passwords.
Disable Direct Root Login: Configure the system to prevent direct root logins via remote services; users should log in as a standard user and use sudo for administrative tasks.

Summary: This box reinforces the concept that misconfigurations are often a more direct path to compromise than software vulnerabilities.
