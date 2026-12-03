# First-Email-Phishing-Analysis
A practical phishing email investigation involving email header analysis, OSINT and DNS checks.
First Email Phishing Analysis

Project Overview

This project documents a practical phishing email investigation completed as part of my MYDFIR Forge SOC Analyst training.

The investigation involved examining a suspicious .eml file, analysing email headers, identifying potential phishing indicators, and using open-source intelligence (OSINT) tools to investigate the sending IP address and domain infrastructure.

Investigation Objectives

* Examine email headers and authentication results.
* Identify suspicious sender and Reply-To information.
* Investigate the sending IP address and domain.
* Review DNS, MX and DMARC records.
* Correlate findings to determine whether the email should be treated as malicious.

Tools Used

* VirusTotal - IP address and domain reputation checks.
* MXToolbox - MX, DNS and DMARC lookups.
* WHOIS - Domain registration research.
* Email header analysis - Examination of authentication and sender information.

Key Findings

The investigation identified several suspicious indicators:

* SPF authentication returned SoftFail.
* No DKIM or DMARC results were reported in the examined email headers.
* The From address differed from the Reply-To address.
* The message contained suspicious beneficiary and payment-related content.
* The email included a spam flag and a spam score of 38.393, against a stated threshold of 5.

OSINT Findings

VirusTotal displayed 0/92 vendor detections for both the domain and sending IP in the scans reviewed. However, the scans were not recent, so these results were not treated as proof of safety.

MXToolbox identified the domain’s MX records, DNS information and the absence of a DMARC record in the lookup performed during the investigation.

Final Assessment

Based on the combined email-header, message-content and OSINT findings, the email was assessed as likely phishing.

The investigation reinforced the importance of correlating multiple indicators instead of relying on a single security tool or reputation result.

Recommended Response

* Do not reply to the suspicious email or interact with its links or attachments.
* Quarantine or delete it according to the organisation’s procedures.
* Where authorised, check for other recipients and possible interaction.
* Preserve the original email and investigation notes as evidence.

Learning Outcomes

This practical exercise strengthened my understanding of:

* Email authentication (SPF, DKIM and DMARC).
* Email header analysis.
* Phishing indicators.
* IP and domain reputation checks.
* DNS and MX record analysis.
* OSINT-based investigation and evidence correlation.

Investigation Report

The sanitised investigation summary is included in this repository.

## Evidence and Screenshots

The following screenshots document selected stages of the investigation:

- Email header analysis
- VirusTotal domain and IP reputation checks
- MXToolbox MX and DNS lookups
- DMARC lookup results
- Sanitised investigation summary

- ### 1. Email Header Analysis
![Email Header Analysis](evidence/email-header-analysis.png)

### 2. Investigation Summary
![Investigation Summary](evidence/investigation-summary.png)

### 3. MXToolbox Results

**DMARC Lookup - Domain: yobow.cn**
![MXToolbox DMARC Lookup](evidence/mxtoolbox-dmarc.png)

**DNS Lookup - Domain: yobow.cn**
![MXToolbox DNS Lookup](evidence/mxtoolbox-dns.png)

**MX Lookup - Domain: yobow.cn**
![MXToolbox MX Lookup](evidence/mxtoolbox-mx.png)

### 4. VirusTotal Results

**Domain Reputation - yobow.cn**
![VirusTotal Domain Reputation](evidence/virustotal-domain.png)

**Additional Domain Results - yobow.cn**
![VirusTotal Additional Domain Results](evidence/virustotal-domain2.png)

**IP Address Reputation - 183.56.179.169**
![VirusTotal IP Reputation](evidence/virustotal-ip.png)

**Additional IP Results - 183.56.179.169**
![VirusTotal Additional IP Results](evidence/virustotal-ip2.png)


Training Programme: MYDFIR Forge | SOC Analyst Training
Project: First Email Analysis

This project was completed as part of my practical learning journey through the MYDFIR Forge SOC Analyst training programme.
Assessment: Likely phishing
