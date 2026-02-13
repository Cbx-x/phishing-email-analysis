🛡 Phishing Email Analysis using Kali Linux
📌 Internship Task

Task 2 – Analyze a Phishing Email Sample
Cyber Security Internship – Elevate Lab

🎯 Objective

To identify phishing characteristics in a suspicious email sample using Kali Linux forensic and reconnaissance tools.

🧰 Tools Used (Kali Linux)

grep – Header extraction

whois – IP & domain ownership analysis

dig – DNS record analysis

nslookup – Reverse DNS lookup

curl – IP intelligence lookup

Git – Version control

GitHub – Repository submission

📂 Project Structure
phishing-analysis/
│
├── sample.eml
├── header-analysis.txt
├── whois-output.txt
├── dig-output.txt
└── README.md

🔍 Analysis Methodology
1️⃣ Email Header Examination

Extracted important header fields:

grep -E "From:|Return-Path:|Received:|SPF|DKIM|Authentication-Results" sample.eml > header-analysis.txt


Checked for:

Sender spoofing

SPF/DKIM failure

Suspicious originating IP

Mismatched Return-Path

2️⃣ IP Address Investigation

Identified public IP from Received: header and analyzed using:

whois <IP_ADDRESS> > whois-output.txt


Extracted:

Country

ISP

Organization

Hosting provider details

Also checked reputation using:

curl ipinfo.io/<IP_ADDRESS>

3️⃣ Domain Investigation

Analyzed suspicious domain:

whois <DOMAIN> >> whois-output.txt
dig <DOMAIN> > dig-output.txt


Checked:

Domain creation date

Registrar information

DNS A and MX records

Reverse DNS mapping

🚩 Phishing Indicators Identified

Suspicious sender domain

Mismatch between Return-Path and From address

Originating IP linked to hosting provider

Newly registered domain

Generic greeting (“Dear Customer”)

Urgent / threatening language

Credential harvesting link

Possible SPF/DKIM authentication failure

🧠 Key Concepts Demonstrated

Phishing detection

Email spoofing analysis

Header forensic investigation

DNS reconnaissance

Threat intelligence gathering

Social engineering identification

⚠ Indicators of Compromise (IOCs)

Malicious IP address

Suspicious domain name

Foreign hosting infrastructure

Threat-based email content

🛡 Conclusion

The email exhibited multiple phishing characteristics including spoofed sender information, suspicious hosting infrastructure, and social engineering tactics.

Kali Linux tools were effectively used to perform header analysis, IP intelligence gathering, and DNS reconnaissance, demonstrating practical cybersecurity investigation skills.

👨‍💻 Author

Name: Cbx-x
Platform: Kali Linux
Internship: Elevate Lab – Cyber Security
