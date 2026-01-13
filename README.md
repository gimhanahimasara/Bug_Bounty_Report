# Bug_Bounty_Report and Try_HackmeRoom


This document is a comprehensive Web Security Assessment Report compiled by T.M.G.H Thennakoon for an academic module (IE2062) at Kandy Uni. It details a two-part practical evaluation focused on identifying, exploiting, and remediating critical web vulnerabilities.

Part 01: Bug Bounty Report
The first section documents an authorized security assessment of the website mywater.lk. Using professional tools like Shodan, Amass, Sublist3r, Nmap, and Burp Suite, the assessor identified two primary vulnerabilities:

Cross-Site Request Forgery (CSRF): A medium-severity flaw in the user account update function that allows attackers to trick authenticated users into making unauthorized account changes.
Clickjacking: Discovered due to missing anti-clickjacking headers (X-Frame-Options), allowing the site to be embedded in malicious iframes to hijack user interactions.

Part 02: TryHackMe Room Design
The second section outlines the creation of a simulated "WebAssault" challenge room on TryHackMe. This educational environment includes four flags hidden behind vulnerabilities mapped to the OWASP Top 10 (2021):

SQL Injection (SQLi): Exploiting a search endpoint to read database data.
Stored Cross-Site Scripting (XSS): Injecting malicious scripts into a comment section.
Insecure Direct Object Reference (IDOR): Changing URL parameters to view unauthorized user invoices.
Local File Inclusion (LFI): Manipulating file parameters to access sensitive server-side configuration files.

The report concludes with a reflection on the technical skills gained, such as manual testing proficiency and the importance of secure coding practices like prepared statements and robust security headers
