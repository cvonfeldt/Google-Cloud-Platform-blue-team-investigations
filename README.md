# Google Cloud Security Investigation (CyberDefenders & GCPGoat) Writeups

### A structured series of Google Cloud Platform (GCP) security investigations focused on cloud incident response, threat hunting, and misconfiguration analysis. Combining CyberDefenders scenarios with GCPGoat attack simulations, each investigation follows real-world SOC workflows to identify, investigate, and scope cloud security events through timeline reconstruction, Google Cloud logging, IAM analysis, and MITRE ATT&CK mapping.

## Topics span IAM abuse, service account compromise, cloud storage exposure, privilege escalation, and GCP attack-path analysis. Investigations leverage Cloud Audit Logs, Cloud Logging, IAM policies, Storage logs, and Google Cloud APIs to trace attacker activity, identify compromised resources, and develop cloud-native detection opportunities.

---

## Investigations

| #  | Investigation   | Platform       | Focus                                                                                                             | Status  |
| -- | --------------- | -------------- | ----------------------------------------------------------------------------------------------------------------- | ------- |
| 01 | GoogleCloudHunt | CyberDefenders | Cloud Audit Logs, IAM Analysis, Cloud Logging, Threat Hunting, MITRE ATT&CK                                       | Planned |
| 02 | GCPGoat         | GCPGoat        | IAM Misconfigurations, Service Account Abuse, Cloud Storage Exposure, Privilege Escalation, Detection Engineering | Planned |

---

## Report Structure

Each investigation follows a consistent format:

```text
Overview        — scenario background and scope
Methodology     — step-by-step analytical approach
Attack Chain    — chronological event reconstruction
IOCs            — IPs, identities, resource names, API calls
ATT&CK Mapping  — tactic and technique identification
Investigation   — evidence, artifacts, Log Explorer queries, and answers
```

---

## Platforms

* CyberDefenders CyberRange Challenges
* GCPGoat
