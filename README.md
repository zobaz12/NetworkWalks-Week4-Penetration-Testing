# NetworkWalks – Week 4

# Penetration Testing Project

Training Program: NetworkWalks – Cybersecurity & Ethical Hacking
Project: Mediroza General Hospital
Assessment Type: Black-Box Penetration Testing
Platform: Windows 10
Status: Preliminary reconnaissance documented

Project Overview

This repository documents my Week 4 practical work in the NetworkWalks Cybersecurity and Ethical Hacking Training Program.

The project introduces the methodology of black-box penetration testing through a hospital web application assessment.

The assigned objectives include initial reconnaissance, identifying potential entry points, examining document security, investigating potential data exposure, and preparing a professional penetration testing report.

Project Objectives

- Conduct initial DNS and HTTP reconnaissance.
- Understand publicly exposed application information.
- Identify potential application entry points.
- Study PDF document security.
- Understand risks associated with sensitive data exposure.
- Document findings and security recommendations.

Tools Used

Tool| Purpose
Windows Command Prompt| Command execution
nslookup| DNS reconnaissance
curl| HTTP header inspection
Google Chrome| Website inspection

Repository Structure

- "01_Project_Scope": Project overview and scope.
- "02_M1_Initial_Access": Initial reconnaissance results and evidence.
- "03_M2_Data_Extraction": Documentation for PDF analysis.
- "04_M3_Data_Exposure": Documentation for data exposure analysis.
- "05_M4_Final_Report": Penetration testing report.
- "06_Learning_Outcomes": Skills and lessons learned.

Initial Reconnaissance Results

DNS Resolution

Command:

nslookup medirozahospital.com

The domain successfully resolved to an IP address.

HTTP Header Inspection

Command:

curl -I https://medirozahospital.com

The server returned:

- HTTP Status: 200 OK
- Content Type: text/html
- Web Server: LiteSpeed

Assessment Notes

The repository documents the activities actually performed and the evidence collected.

The initial reconnaissance results do not establish the presence of exploitable vulnerabilities.

The remaining assessment objectives are documented as outstanding until supported by verified testing evidence.

Ethical Considerations

This repository is intended for educational documentation.

No patient reports, personal information, passwords, confidential employee records, or other sensitive data should be published.

Only authorized, non-sensitive evidence and appropriately redacted screenshots should be included.

Learning Focus

This project supports practical learning in:

- Network reconnaissance
- DNS fundamentals
- HTTP protocol analysis
- Web application security
- Security documentation
- Risk assessment

Program: NetworkWalks Cybersecurity & Ethical Hacking Training Program

