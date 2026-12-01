# 🏦 Third-Party Cloud Storage Vendor Risk Assessment (Banking)

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Topic](https://img.shields.io/badge/Topic-Vendor%20Risk%20Assessment-green)
![Purpose](https://img.shields.io/badge/Purpose-Education%20%26%20Research-lightgrey)

---

## 📌 Author Information

| Field | Details |
|---|---|
| **Name** | Damilola Bello |
| **Email** | bdamilola181@gmail.com |
| **AltSchool ID** | ALT/SOE/025/3574 |

---

## 📑 Table of Contents

1. [Vendor Risk Assessment Scope](#vendor-risk-assessment-scope)
2. [Risk Register](#risk-register)
3. [Mitigation Measures](#mitigation-measures)
4. [Compliance Considerations](#compliance-considerations-for-vendor-evaluation)
5. [Continuous Monitoring Plan](#continuous-monitoring-plan)

---

## Vendor Risk Assessment Scope

To ensure secure cloud storage for the bank with a third-party cloud storage vendor, the following areas need to be evaluated in the risk assessment:

1. Data privacy and protection methods (at rest and in transit)
2. Disaster recovery and incident response plan
3. Regulatory and compliance positioning
4. Data processing and consent agreement
5. Physical data center security

---

## Risk Register

| Risk ID | Description | Likelihood | Impact | Risk Rating | Owner | Mitigation Strategy |
|---|---|---|---|---|---|---|
| R-01 | **System downtime** — the organization is unable to access sensitive information stored on the cloud due to a system downtime of the third-party cloud vendor | 3 | 4 | 12 (🟠 High) | CSP | Implement a hybrid storage system making provision for backups and redundant systems |
| R-02 | **Regulatory non-compliance** (data hosted in an unapproved offshore region) — can trigger statutory fines and administrative sanctions from regulatory agencies | 3 | 5 | 15 (🟠 High) | CSP | Ensure the vendor complies with regulatory standards and stores data in approved regions. Certifications of compliance should be requested from the vendor |
| R-03 | **Data breach** — unauthorized access to sensitive personal customer information | 2 | 5 | 10 (🟡 Medium) | CSP | The vendor should enforce strong data encryption policies. The bank must maintain absolute ownership of the encryption keys, with the vendor having zero visibility into the clear-text keys |
| R-04 | **Insider threat from the vendor** — an employee illicitly extracting customer data | 3 | 5 | 15 (🟠 High) | CSP | Zero Trust architecture should be enforced by strictly granting least-privileged access and frequently auditing user and service accounts using provider IAM tools. A data loss prevention (DLP) tool should also be incorporated to monitor and restrict the movement of sensitive data |
| R-05 | **Misconfiguration of cloud resources** — cloud storage buckets or databases exposed to the public internet without proper access restrictions | 4 | 5 | 20 (🔴 Severe) | CSP | Virtual Private Clouds (VPCs), VPNs, and private endpoints should be utilized to hide critical servers and databases from the public internet |
| R-06 | **Insecure API** | 4 | 5 | 20 (🔴 Severe) | CSP | An API gateway should be implemented. An automated security scanner should also continually log all active endpoints and terminate unmonitored routes |

---

## Mitigation Measures

| Risk | Mitigation Measures |
|---|---|
| **R-01: System downtime** | Implement a hybrid storage system making provision for backups and redundant systems |
| **R-02: Regulatory non-compliance** | Ensure the vendor complies with regulatory standards and stores data in approved regions. Certifications of compliance should be requested from the vendor |
| **R-03: Data Breach** | The vendor should enforce strong data encryption policies. The bank must maintain absolute ownership of the encryption keys, with the vendor having zero visibility into the clear-text keys |
| **R-04: Insider Threat** | Zero Trust architecture should be enforced by strictly granting least-privileged access and frequently auditing user and service accounts using provider IAM tools. A data loss prevention tool should also be incorporated to monitor and restrict the movement of sensitive data |
| **R-05: Misconfiguration of Cloud Resources** | Virtual Private Clouds (VPCs), VPNs, and private endpoints should be utilized to hide critical servers and databases from the public internet |
| **R-06: Insecure API** | An API gateway should be implemented. Also, an automated security scanner to continually log all active endpoints and terminate unmonitored routes |

---

## Compliance Considerations for Vendor Evaluation

While evaluating the third-party cloud storage vendor, the following regulatory compliance measures should be considered:

1. **Data privacy** — Does the cloud service provider support real-time data masking and tokenization, ensuring sensitive data is not visible to anyone?
2. **Data duplication controls** — Are strict measures in place by the cloud service provider to ensure that data is not duplicated to lower test environments?
3. **Data consent enforcement** — Does the cloud storage provider's storage structure allow for absolute deletion of user history across all backup tiers, if required by the user?
4. **Data loss prevention** — Does the cloud service provider have data loss prevention tools that continually scan, automatically detect, and block unencrypted customer data leaks?

---

## Continuous Monitoring Plan

The bank must establish a continuous monitoring cadence to track the vendor's operational health. An effective approach includes daily, monthly, and yearly monitoring plans.

### Daily

- An automated SIEM tool should be established between the cloud vendor's security logs and the bank's central security management to flag unauthorized configuration changes immediately.
- An automated compliance tool should be deployed to continuously scan the cloud environment for exposed storage buckets or unencrypted data.

### Monthly

- Review the vendor's service performance against the signed Service Level Agreement (SLA).
- Inspect the vendor's patch compliance logs to confirm that critical vulnerabilities are remediated within the bank's mandated timeline.

### Yearly

- Re-evaluate updated copies of the vendor's compliance certificates, such as ISO certifications, SOC 2 Type 2 audits, and PCI DSS compliance certificates.
- The bank's licensed Data Protection Compliance Organization (DPCO) should audit the vendor's data processing workflows as part of the bank's mandatory statutory annual filing.

---

