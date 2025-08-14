# CST8919 – DevOps Security and Compliance
## Assignment 2 – Cloud Service Alternatives Report
**Name:** Samir Mishra  
**Student ID:** 041165199  
**Date:** August 15, 2025  

---

## Objective
This report compares key Azure security, monitoring, and governance services studied in CST8919 with their closest equivalents in **Amazon Web Services (AWS)** and **Google Cloud Platform (GCP)**. It provides an overview, core features, compliance capabilities, pricing considerations, and DevSecOps integration potential for each.

---

## 1. Service Mapping Table (Quick Reference)

| Azure Service | AWS Equivalent | GCP Equivalent |
|---------------|---------------|----------------|
| **Microsoft Entra ID (Azure AD)** | AWS IAM + AWS SSO (IAM Identity Center) | Google Identity Platform + Cloud IAM |
| **Azure Monitor & Log Analytics** | Amazon CloudWatch + AWS CloudTrail | Google Cloud Monitoring + Cloud Logging |
| **Azure Policy** | AWS Config + AWS Organizations SCPs | Google Organization Policy Service |
| **Microsoft Defender for Cloud** | AWS Security Hub + Amazon Inspector + GuardDuty | Google Security Command Center (SCC) |
| **Microsoft Sentinel (SIEM/SOAR)** | Amazon Security Lake + AWS OpenSearch SIEM (partner) | Chronicle Security Operations (formerly Chronicle SIEM) |

---

## 2. Service Comparisons

### **1. Microsoft Entra ID (Azure AD)**
**AWS Equivalent:**  
- **AWS Identity and Access Management (IAM):** Manages users, groups, and permissions.  
- **AWS IAM Identity Center (AWS SSO):** Provides centralized SSO and federation.  

**GCP Equivalent:**  
- **Google Cloud IAM:** Role-based access management.  
- **Google Identity Platform:** Authentication (OAuth 2.0, SAML, OpenID Connect) and SSO.  

**Core Features:**
- **Azure:** SSO, MFA, Conditional Access, RBAC, B2B/B2C identity management.  
- **AWS:** Policy-based permissions, MFA, centralized SSO across AWS accounts.  
- **GCP:** IAM roles & policies, Identity Federation, Cloud Identity for workforce & customer access.  

**Security & Compliance:**
- **All:** ISO 27001, SOC 1/2/3, GDPR, HIPAA, FedRAMP.  
- Conditional access & MFA supported across all.  

**Pricing:**
- **Azure:** Free tier, P1 & P2 licenses for advanced features.  
- **AWS:** IAM free, SSO free; charges for connected directory services.  
- **GCP:** IAM free; Identity Platform pay-as-you-go based on authentication requests.  

**DevSecOps Integration:**
- Integrates with CI/CD pipelines for role-based deployment permissions, secure secrets storage, and automated provisioning via IaC (Terraform, ARM, CloudFormation, Deployment Manager).  

---

### **2. Azure Monitor & Log Analytics**
**AWS Equivalent:**  
- **Amazon CloudWatch:** Metrics, logs, alarms.  
- **AWS CloudTrail:** Governance, compliance, operational audit logging.  

**GCP Equivalent:**  
- **Google Cloud Monitoring:** Metrics, uptime checks, dashboards.  
- **Google Cloud Logging:** Centralized log ingestion, analysis.  

**Core Features:**
- **Azure:** Unified monitoring hub, KQL for log analysis, alert rules.  
- **AWS:** EventBridge for automated responses, metric filters in CloudWatch Logs.  
- **GCP:** Logs Explorer with advanced queries, alert policies, Ops Agent.  

**Security & Compliance:**
- All integrate with their respective security hubs/SIEMs, provide immutable logging, and meet enterprise compliance standards.  

**Pricing:**
- Pay-per-ingested GB + retention charges.  
- AWS and GCP offer free tier quotas per month.  

**DevSecOps Integration:**
- Log-driven triggers for pipeline halts, anomaly detection, automated remediation scripts.  

---

### **3. Azure Policy**
**AWS Equivalent:**  
- **AWS Config:** Resource compliance auditing and remediation.  
- **AWS Organizations SCPs:** Restrict actions at account/org level.  

**GCP Equivalent:**  
- **Organization Policy Service:** Resource restrictions at org/folder/project level.  

**Core Features:**
- **Azure:** Deny or audit resource creation/modification, auto-remediation, compliance dashboard.  
- **AWS:** Config rules, auto-remediation via SSM documents.  
- **GCP:** Policy constraints (e.g., restrict VM images, block external IPs).  

**Security & Compliance:**
- Ensures continuous compliance with standards like CIS, NIST, ISO.  

**Pricing:**
- Azure Policy, AWS Config, and GCP Org Policy generally free; AWS Config charges per rule evaluation beyond free tier.  

**DevSecOps Integration:**
- Preventive guardrails in IaC pipelines, enforcing security & compliance before deployment.  

---

### **4. Microsoft Defender for Cloud**
**AWS Equivalent:**  
- **AWS Security Hub:** Centralized security findings.  
- **Amazon Inspector:** Vulnerability scanning.  
- **Amazon GuardDuty:** Threat detection.  

**GCP Equivalent:**  
- **Security Command Center (SCC):** CSPM + CWPP + vulnerability scanning.  

**Core Features:**
- **Azure:** CNAPP with DevSecOps, CSPM, CWPP.  
- **AWS:** Split across multiple services (Security Hub, Inspector, GuardDuty).  
- **GCP:** SCC combines asset inventory, threat detection, vulnerability reports.  

**Security & Compliance:**
- Continuous compliance scanning, misconfiguration alerts, vulnerability reports.  

**Pricing:**
- Pay-per-resource or per scan; free tier for limited checks.  

**DevSecOps Integration:**
- Security scanning in CI/CD (IaC templates, container images), automatic ticketing and remediation.  

---

### **5. Microsoft Sentinel (SIEM/SOAR)**
**AWS Equivalent:**  
- **Amazon Security Lake:** Centralized security data storage.  
- **Partner SIEM (Elastic, Splunk) on AWS:** SIEM capabilities.  

**GCP Equivalent:**  
- **Chronicle Security Operations:** SIEM + SOAR with threat hunting & playbooks.  

**Core Features:**
- **Azure:** Cloud-native SIEM/SOAR, KQL-based analytics, playbooks via Logic Apps.  
- **AWS:** Security Lake + partner integrations for analytics & SOAR.  
- **GCP:** Chronicle for threat hunting, detection rules, case management.  

**Security & Compliance:**
- Support for MITRE ATT&CK framework, compliance dashboards.  

**Pricing:**
- Pay-per-GB ingested + retention costs.  
- AWS Security Lake storage costs; partner SIEM pricing varies.  
- Chronicle charges by data ingestion volume.  

**DevSecOps Integration:**
- Automated incident response playbooks, integration with monitoring, IaC, and ticketing systems.  

---

## 3. Narrative Analysis
Azure offers an **integrated security and compliance ecosystem** with seamless service interconnection (Entra ID, Policy, Monitor, Defender, Sentinel). AWS and GCP provide equivalent capabilities but often split them across multiple services, requiring more integration effort.  
- **AWS** strengths: Granular IAM, mature logging (CloudTrail), deep ecosystem for security automation.  
- **GCP** strengths: Unified policy enforcement, SCC’s centralized approach, Chronicle’s scale for threat detection.  
- **Azure** strengths: Tight integration between governance, monitoring, and security tools in a single platform.  
