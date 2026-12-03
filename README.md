# Labs and Write-ups

Smaller hands-on labs and notes. Each lab gets its own folder with a short write-up, and the PDF write-up goes inside it.

## PortSwigger Web Security Academy

19 labs written up with the payload, the reasoning and screenshots: 11 XSS labs (reflected, stored and DOM-based, plus using XSS to steal cookies and capture passwords), DOM-based open redirect, 2 clickjacking labs, and 5 information disclosure labs (error messages, a debug page, backup files, authentication bypass using the TRACE method, and git history). I have also completed access control, authentication, path traversal and OS command injection labs.

## Web CTF challenges

Write-ups for web challenges from picoCTF, including cookie-based challenges.

## Nmap baseline scan and timing comparison

A baseline scan of two vulnerable VMs with enumeration tables, a shortlist of the five most promising services to attack on each, and a -T2 versus -T4 comparison captured with tshark and Wireshark. Packets per second were about 11x higher with -T4 on the Windows 7 host and about 20x higher on Metasploitable3.

## Passive recon: zonetransfer.me

Recon of a domain built for DNS practice using WHOIS, DNS records, subfinder, Shodan and search OSINT, plus an AXFR zone transfer against its name servers, which is the one active step.

## Networking fundamentals

The TCP three-way handshake, subnetting a /26, mapping common attacks to OSI layers, a ping and curl capture between Kali and Metasploitable in Wireshark, and the TryHackMe Introductory Networking room.

## IS audit and risk management research

Study notes on IS audit methodology and domains, regulatory requirements versus standards versus frameworks (NRB IT Guidelines, ISO/IEC 27001:2022, NIST CSF and RMF), and the six steps of risk management.

## Web application assessment: DVWA with OWASP ZAP

Set up Metasploitable 2 with DVWA and ran automated and manual testing with OWASP ZAP. Found and exploited SQL injection, XSS, command injection and file upload vulnerabilities, with a report that includes CVSS scores and a prioritized remediation plan.

## Phishing URL investigation

Investigated a suspicious gift-card domain (bigmart-gift[.]com) using WHOIS, urlscan.io and VirusTotal, and walked through the abuse reporting workflow, including Nepal's CERT.

## Vulnerability scanning with Trivy

Scanned vulnerable Python/Flask apps and Docker images for CVEs and secrets, fixed high and critical findings by upgrading dependencies, and generated HTML reports.

## DevSecOps pipeline hardening

Hardened a Node.js CI/CD pipeline with GitHub Secrets, Snyk scanning and Dependabot.

## Security alert automation

A Flask webhook listener that receives, logs and responds to security alerts, with conditional logic and optional Slack or email notifications for SOAR-style workflows.

## Password cracking with John the Ripper

Created password-protected ZIP files and cracked them with zip2john and the rockyou wordlist, then looked at what weak encryption means for defenders.

## What I learned

Working through the PortSwigger labs taught me to look at where my input ends up before choosing a payload, whether that's plain HTML, an attribute, a JavaScript string or a DOM sink, because the right payload changes every time. A lot of the labs were really about filters that only half work, like encoding angle brackets but not quotes. The recon and scanning labs also showed me how timing options like Nmap -T2 and -T4 change how noisy a scan looks on the network.
