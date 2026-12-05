# Networkwalks Internship – Week 4
## Web Application Security Assessment – Mediroza General Hospital

### Project Overview
This project documents a Week 4 internship security assessment focused on the Mediroza General Hospital website and its Patient Portal.

The assessment involved reviewing publicly accessible website pages, examining the patient login interface, observing the patient report listing, and evaluating the password protection of downloadable pathology PDF reports.

The project focuses on identifying potential security weaknesses, understanding their impact, and providing practical recommendations to improve web application security and protect sensitive patient information.

### Objectives
- Understand the structure of a healthcare web application.
- Review the public-facing website and patient portal.
- Examine authentication-related responses.
- Evaluate password protection used for PDF reports.
- Identify potential security risks involving sensitive information.
- Document findings and recommend appropriate security improvements.

### Scope of Assessment
The assessment covered the following areas:

1. **Website Analysis**
   - Home page
   - About page
   - Doctors page

2. **Patient Portal Analysis**
   - Login interface
   - Username validation response
   - Patient report listing

3. **PDF Security Assessment**
   - Password-protected pathology reports
   - Password strength observation
   - Document confidentiality

4. **Security Review**
   - Authentication feedback
   - Sensitive information exposure risks
   - Report access protection

### Tools and Environment
- Kali Linux
- Mozilla Firefox
- Browser-based PDF password analysis tool
- PDF document viewer

### Key Security Findings

| ID | Security Observation | Risk Level |
|---|---|---|
| F-01 | Weak PDF password protection | High |
| F-02 | Username-specific login error message | Medium |
| F-03 | Sensitive patient report information | Medium |
| F-04 | Public website information exposure | Low |

### Recommendations
- Implement strong and randomly generated PDF passwords.
- Use generic authentication error messages.
- Apply rate limiting to login attempts.
- Enforce proper authorization for every patient report download.
- Protect sensitive patient information.
- Regularly review website security configurations.
- Follow secure document storage and access-control practices.

### Project Deliverables
- Detailed Week 4 Penetration Testing Final Report (PDF).
- Website analysis screenshots.
- Patient portal assessment screenshots.
- PDF password security evidence.
- Security findings and remediation recommendations.

### Conclusion
This Week 4 project provided practical exposure to web application security assessment, patient portal analysis, and document security evaluation.

The assessment highlighted the importance of strong password protection, secure authentication mechanisms, proper access control, and confidentiality of sensitive healthcare information.

The findings and recommendations documented in this project aim to improve awareness of common web application security risks.

### Project Information
- **Internship:** Networkwalks
- **Project:** Week 4 – Web Application Security Assessment
- **Target Application:** Mediroza General Hospital
- **Tester:** Kavitha G.
- **Page ID:** B084A

### Disclaimer
This repository is intended for educational and internship documentation purposes only. Any security testing or validation must be performed with explicit authorization from the respective system owner. No unauthorized access or testing is intended.

---

**Project Status:** Completed – Week 4
