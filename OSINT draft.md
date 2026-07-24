## Overview & Purpose
Today I decided to practice using standard, open-source intelligence tools such as `crt.sh`, `nslookup`, and `WHOIS` to build a passive digital footprint profile. This exercise is entirely for self-practice, skill development, and building my technical portfolio.

**Intelligence Assessment**: IBM  
**Classification**: Passive OSINT Domain Footprint Assessment  
**Date of Assessment**: July 23, 2026  
**Analyst**: Cynthia

**1\. Executive Summary**

Objective: To conduct a passive, non-intrusive evaluation of the public-facing digital and organizational footprint of IBM to assess general exposure themes.

Key Findings:

The organization maintains a mature, highly structured public digital footprint with standard certificate hygiene and clear separation of corporate and auxiliary entities.

Publicly indexed assets reflect standard enterprise architecture, utilizing mainstream cloud providers and content delivery networks (CDNs).

No obvious publicly exposed vulnerabilities or misconfigurations were identified during the passive reconnaissance period.   
DISCLAIMER: \!This assessment does not represent a comprehensive security audit\!

**2\. Rules of Engagement & Scope**

Methodology: 100% passive collection utilizing public records, certificate transparency logs, DNS queries, and OSINT frameworks.

Constraints:

* No active scanning (e.g., Nmap, port sweeps against targets).

* No exploitation attempts or vulnerability probing.

* No authentication attempts or brute-forcing.

* No direct interaction with proprietary target servers or infrastructure.


**3\. Methodology & Tooling**

Here are the specific public tools and sources used during the collection phase.

Domain & Network Intelligence: WHOIS records, crt.sh (Certificate Transparency logs), public DNS databases, and nslookup.

### **4\. Findings & Analysis**

### **4.1. Core Production & Corporate Footprint**

Analysis of root certificate issuances via commercial authorities (`Google Trust Services`) highlights the organization's primary public-facing production perimeter:

* **`dcs.ibm.com`**: Digital Certificate Service and delivery architecture.  
* **`data.ibm.com`**: Centralized data platform and cloud fabric routing.  
* **`sasc.ibm.com`**: Security access, compliance, and auditing nodes.  
* **`fedcat.ibm.com`**: Federal-accredited compliance and public sector cloud routing.

### **4.2. Cloud Sandbox & Development Segmentation**

Analysis of automated certificate issuers (`Let's Encrypt`) indicates structured segregation between production environments and temporary agile/testing nodes:

* **TechZone Environments:** Identification of regional physical data center clusters (e.g., Dallas `dal14` and Poughkeepsie `pok-lb`) hosting short-term testing infrastructure.  
* **SaaS Administrative Gateways:** Isolated jump boxes and bastion hosts (`bastion-mq-saopaulo`) identified for regional software-as-a-service management.  
* **AI & Product Sandboxes:** Dedicated feature-branch development endpoints (e.g., `dev-wotrain.watson-orchestrate.ibm.com`) mapped to specific internal engineering pipelines.

### **4.3. Domain Governance & Registrar Security**

An evaluation of administrative domain controls highlights strict adherence to enterprise-grade perimeter protection:

* **Registrar Trust & Management:** Utilization of specialized corporate registrars (e.g., CSC Corporate Domains, Inc.) to mitigate supply chain risks, domain hijacking, and unauthorized modifications.  
* **EPP Security Status Locks:** Implementation of restrictive domain states—including `clientTransferProhibited`, `serverDeleteProhibited`, and `serverTransferProhibited`—to prevent malicious or accidental administrative changes.  
* **Privacy & Compliance Redaction:** Enforcement of robust RDAP/WHOIS data redaction policies to safeguard internal corporate stakeholders and administrative contact channels against social engineering, targeted phishing, and reconnaissance exposure.

### **4.4. Email Security & SaaS Footprint Analysis**

An enumeration of DNS TXT and Mail Exchange (MX) records reveals the organization's external communication gateways and third-party SaaS verification integrations:

* **Inbound Mail Security Gateway:** MX records route through **Proofpoint** (`pphosted.com`), indicating centralized commercial email filtering and threat protection.  
* **Email Spoofing Protection (SPF):** Configured with strict Sender Policy Framework (`-all` hard-fail enforcement), ensuring only authorized Proofpoint servers can transmit mail on behalf of the domain.  
* **Third-Party SaaS Ecosystem:** Identification of enterprise service verification tags embedded in TXT records, mapping out vendor dependencies including:  
  * **Cloud Infrastructure & Productivity:** Microsoft and Google.  
  * **Collaboration & Issue Tracking:** Atlassian (Jira/Confluence).  
  * **Security & Device Management:** HackerOne, Jamf, and Dynatrace.  
  * **Development & Infrastructure:** Docker and MongoDB.

### **5\. Observation:** 

### **External Digital Footprint & SaaS Exposure**

* **Context:** Public DNS records, certificate transparency logs, and mail exchanger configurations collectively reveal an expansive external enterprise footprint, including third-party SaaS verification tokens (Atlassian, Microsoft, Google, Docker) and managed email security gateways (Proofpoint).  
* **Recommendation:** Periodically audit public DNS records and TXT verification tags to purge orphaned subdomain or service verifications. Maintaining a clean external perimeter ensures that retired or legacy third-party integrations cannot be leveraged for unauthorized resource claiming or targeted social engineering pretexts.

**6\. Conclusion**

The public footprint of IBM aligns with a mature, security-conscious enterprise. The digital infrastructure demonstrates standard hygiene practices, though continuous monitoring of third-party DNS verification records is essential to ensure that legacy or unmaintained SaaS integrations are regularly audited and pruned. 
