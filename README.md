# PENETRATION TESTING REPORT

## Mediroza General Hospital

**Prepared as part of the NetworkWalks Cybersecurity Internship**

| Report Information | Details |
|---|---|
| Client | Mediroza General Hospital |
| Assessment Type | Black-Box Penetration Testing |
| Target | `https://medirozahospital.com` |
| Internship | NetworkWalks |
| Batch | B084 |
| Assessment Duration | 5 Days |
| Report Type | Confidential – Educational Assessment |

---

# 01. Executive Summary

## 1.1 Overview

A black-box penetration testing assessment was conducted against Mediroza General Hospital's web infrastructure as part of the NetworkWalks Cybersecurity Internship. The assessment focused on identifying security weaknesses, investigating potential unauthorised access, analysing document security and examining exposed resources.

During the assessment, weaknesses were identified in the web application's input handling and the exposure of sensitive resources. The investigation also revealed an accessible backup resource containing confidential organisational information.

The assessment demonstrated that weaknesses in application security and the exposure of improperly protected resources can create significant risks to confidentiality.

## 1.2 Key Findings

- SQL injection vulnerability identified in the patient portal.
- Access to confidential patient documents demonstrated.
- Password protection on retrieved PDF documents investigated and access recovered.
- Sensitive organisational information exposed through an accessible backup resource.

## 1.3 Overall Security Assessment

The identified weaknesses indicate that the web application and exposed resources require immediate security improvements. Particular attention should be given to database query security, access controls, document protection and the removal of exposed backup files.

---

# 02. Scope and Methodology

## 2.1 Scope

The assessment was conducted against the authorised target provided as part of the NetworkWalks training project.

| Scope Item | Details |
|---|---|
| Target Website | `https://medirozahospital.com` |
| Assessment Type | Black-Box Penetration Testing |
| Testing Approach | Reconnaissance, manual investigation and vulnerability assessment |
| Duration | 5 Days |

Testing was limited to the authorised target and the agreed project scope.

## 2.2 Methodology

The assessment followed a structured penetration testing approach.

### Phase 1 – Reconnaissance

Information gathering was performed using WHOIS, WhatWeb and Nslookup to collect publicly available information and identify relevant web application resources.

### Phase 2 – Web Application Investigation

The patient portal was examined to understand its behaviour and identify potential security weaknesses in input handling and authentication.

### Phase 3 – Document Security Analysis

Retrieved PDF documents were examined to understand their encryption and investigate password recovery using the provided training tools.Dictionary-based password recovery is done. password.txt wordlist sourced from <a href="https://www.openwall.com/passwords/wordlists/">password wordlist</a>.


### Phase 4 – Exposed Resource Investigation

Publicly accessible website resources were examined, including information disclosed through the site's public configuration resources. An exposed backup resource was investigated.

### Phase 5 – Reporting

The identified weaknesses, observations, risk implications and recommendations were documented in this report.

## 2.3 Tools Used

- WHOIS
- WhatWeb
- Nslookup
- Web browser and manual testing
- NetworkWalks PDF password recovery tools

---

# 03. Findings and Evidence

## Finding 01 – SQL Injection in the Patient Portal

### Description

During the investigation of the patient portal, unexpected input was submitted to an application input field. The application returned a SQL syntax-related error, indicating improper handling of user input.

Further manual testing demonstrated that the input-handling weakness could be exploited to bypass the portal's authentication mechanism within the authorised training exercise.

### Impact

- Potential unauthorised access to restricted application resources.
- Exposure of confidential patient documents.
- Potential compromise of sensitive information.
- Risk of further database-related compromise depending on the application's database privileges and configuration.

### Evidence

<img src="1.png" alt="SQL injection evidence">
<img src="2.png" alt="SQL injection login evidence">
<img src="3.png" >
---

## Finding 02 – Exposure of Confidential Patient Documents

### Description

Following the identification of the authentication weakness, access to the restricted patient portal was demonstrated. Three encrypted PDF documents associated with the project were retrieved.



### Impact

- Potential confidentiality breach involving patient information.
- Unauthorised access to restricted medical documents.
- Potential privacy and regulatory implications.

### Evidence

<img src="4.png" >
<img src="5.png" >
<img src="6.png" >

---

## Finding 03 – Weak Protection of PDF Documents

### Description

The retrieved PDF files were encrypted. An encryption analysis and password recovery exercise was conducted using the provided NetworkWalks training tools.

Access to all three encrypted documents was successfully recovered during the exercise.

### Impact

- Confidential information may remain accessible when document passwords are weak or predictable.
- Password-protected documents may provide insufficient protection against offline password recovery.
- Sensitive data may be exposed if documents are distributed without stronger protection mechanisms.

### Evidence
<img src="7.png" >
<img src="8.png" >
<img src="9.png" >


---

## Finding 04 – Exposure of Sensitive Information Through a Backup Resource

### Description

During the investigation of publicly accessible website information, a resource disclosed through the website's public configuration information led to the discovery of an exposed backup file.

The backup file contained sensitive organisational information, including staff and shareholder-related data and salary information.

<img src="10.png" >
<img src="11.png" >


### Impact

- Exposure of confidential organisational information.
- Potential privacy risks for employees and other individuals.
- Potential financial, reputational and operational consequences.
- Possible misuse of disclosed organisational information.


---

# 04. Risk Ratings

The following severity ratings are provisional assessment ratings based on the observed exposure and potential impact. They should be confirmed through the organisation's formal risk assessment process.

| Finding | Proposed Severity | Justification |
|---|---|---|
| SQL Injection in Patient Portal | Critical | Authentication bypass may enable access to restricted resources and potentially expose sensitive information. |
| Confidential Patient Document Exposure | Critical | Exposure of sensitive medical information presents substantial confidentiality and privacy risks. |
| Weak PDF Protection | High | Recovery of document access demonstrates that the protection applied to the documents was insufficient against the tested recovery approach. |
| Exposed Backup Resource | Critical | Public exposure of confidential staff, shareholder and salary-related information presents a significant information disclosure risk. |

Severity ratings reflect the demonstrated impact within the training assessment and should not be interpreted as a formal CVSS score.

---

# 05. Recommendations and Remediation

## 5.1 SQL Injection

- Use parameterised queries and prepared statements.
- Validate user input on the server side.
- Disable detailed database error messages.
- Apply least-privilege permissions to database accounts.

## 5.2 Patient Document Exposure

- Implement proper authentication and authorisation.
- Restrict access to patient documents.
- Prevent unauthorised direct access to sensitive files.

## 5.3 PDF Document Protection

- Use strong, unique passwords for sensitive documents.
- Apply appropriate encryption and secure key management.
- Avoid insecure distribution of confidential documents.

## 5.4 Backup File Exposure

- Remove publicly accessible backup files.
- Store backups outside the public web directory.
- Restrict access to backup resources.

## 5.5 Confidential Data Exposure

- Restrict access to sensitive organisational information.
- Apply least-privilege access controls.
- Monitor access to confidential resources.

---

# Conclusion

The black-box penetration testing assessment identified significant weaknesses involving web application input handling, restricted document access, document password protection and exposed backup resources.

The findings demonstrate the importance of secure application development, effective access control, secure document handling and proper management of publicly accessible web resources.

Addressing the identified vulnerabilities and implementing the recommended remediation measures would help reduce the risk of unauthorised access and confidential information exposure.

---

## Disclaimer

This report was prepared as part of an authorised educational cybersecurity training exercise through NetworkWalks.

This document has been redacted for portfolio and educational purposes. 

The assessment was performed within the authorised training scope. 
