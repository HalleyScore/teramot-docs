---
title: "🔐 Compromisos de seguridad y confidencialidad"
linkTitle: "Compromisos de seguridad y confidencialidad"
weight: 40
---

> [!NOTE]
> Este documento forma parte de nuestro informe SOC 2 y se publica únicamente en inglés, que es la versión que rige.

These are the commitments Teramot makes to its customers regarding the security and confidentiality of the Teramot Data Engineering Platform, together with the requirements we set for ourselves to meet them. They supplement the [Terms of Service](/es/compliance/Transparency/terms-of-service/) and the [Privacy Policy](/es/compliance/transparency/privacy-policy/), and they are the objectives against which our controls are examined in our SOC 2 report.

**Effective date:** 13 August 2026 · **Last revised:** 1 December 2026 · **Applies to:** the Teramot Data Engineering Platform, hosted in AWS `us-east-1`.

---

## Security

### S1 · Your data is not accessible to other customers

Every project is assigned a unique use case identifier that segments its resources: its own data catalog database and its own dedicated storage prefix. Access tokens are resolved to exactly one use case **on our servers** — the client never supplies a tenant identifier, and no API operation accepts one — so a token cannot be made to address another customer's data. Customers using direct query access receive credentials whose permissions enumerate only their own databases and storage prefixes.

### S2 · Your data is encrypted at rest and in transit

**At rest:** AES-256 across our production database clusters, object storage, key-value stores, block volumes and infrastructure state. Credentials you provide for your source systems saved since November 2026 are additionally sealed field by field with AES-256-GCM under a versioned key ring; credentials saved before then are protected by the database's storage encryption until they are re-sealed. Credentials are decrypted only at the moment of use, never written to logs, and shared only with the ingestion service that connects to your source, which stores them encrypted under its own key ring.

**In transit:** TLS 1.2 minimum, TLS 1.3 supported, on all public endpoints, with HTTP redirected to HTTPS. The message bus between services requires TLS, and private-connection traffic uses mutual TLS: the network gateway's calls to the control plane and extractor sessions through the connection proxy. Administrative access runs over a dedicated VPN.

### S3 · Access to your data is restricted and reviewed

Access to production is granted on a least-privilege basis through federated single sign-on, with sessions of at most four hours. Two-factor authentication is required for every member of our source-code organization and for platform administrators. Our personnel hold no standing database passwords. All administrative access requires the VPN. **Access rights are reviewed at least quarterly**, and changes are tracked to completion. Personnel access is revoked within three business days of termination.

Teramot personnel do not access customer business data in the ordinary course of operating the platform. Where access is technically necessary to operate or support the service, it is limited to authorized administrators and recorded in our audit logs.

### S4 · Unauthorized and anomalous activity is detected

Continuous threat detection across our cloud control plane, DNS, network flow, object storage and runtime layers, with findings routed to our security on-call. Every management API call in every cloud account and region is recorded in an organization-wide audit trail with log file integrity validation, retained 365 days. Network flow logs are retained 365 days. Application write actions are recorded with actor, endpoint and timestamp. Automated alarms cover error rates, latency, host health and database resource thresholds.

### S5 · Vulnerabilities are identified and remediated

Vulnerability scanning runs at least quarterly across external-facing systems. Dependency vulnerability alerts are enabled on every repository, and every change to the core application runs security linters and a secret scan. **An independent penetration test is performed at least annually**, and findings are tracked to closure on our security board with critical and high severity prioritized.

### S6 · Changes are authorized, tested and traceable

All infrastructure is defined as code. Every application change merges through a pull request that must pass automated tests, a secret scan and a required automated code review. Deployments run through federated CI with no static credentials, and promote through development and staging before production.

### S7 · Security incidents are contained, investigated and communicated

We maintain a documented incident response plan, tested at least annually. Where an incident affects your data, **we notify you within 72 hours of confirmed identification**, and provide a written post-incident report including root cause and corrective action.

---

## Confidentiality

### C1 · Your data is used only to serve you

We do not train models of our own. We procure third-party model inference under terms that exclude API traffic from provider training. Code and analyses generated within your project stay within your project and are not exposed to any other customer. We perform no fine-tuning on customer data.

### C2 · Data is classified and handled by sensitivity

We maintain a data classification policy under which customer data receives the strictest handling requirements, with documented retention and disposal procedures.

### C3 · Your data is retained only while you are a customer

Business data is retained for the life of the agreement. On termination we execute a documented deletion procedure covering object storage, the data catalog, application metadata, usage records and tracing data, and issue written confirmation of destruction on completion.

### C4 · Confidentiality extends to our people and our suppliers

All personnel sign confidentiality agreements at onboarding. Written agreements with our vendors and subprocessors carry confidentiality commitments. No subcontractor has access to our production environment.

---

## Independent assurance

Our controls over these commitments are examined by an independent service auditor under **SOC 2**. Our report is available under NDA — see [SOC 2 Report Access](/es/compliance/about/#acceso-al-informe-soc-2).

We rely on the following subservice organizations, whose own controls are necessary alongside ours: **Amazon Web Services** for cloud infrastructure, and **Anthropic** and **OpenAI** for model inference.

## Your responsibilities

Some of these commitments depend on controls at your end — protecting the access tokens and credentials we issue you, scoping the source-system credentials you provide us, and notifying us of personnel changes. These are set out in full as complementary user entity controls in our SOC 2 report.

## Contact

Security questions, vulnerability reports and incident notifications: **[security@teramot.com](mailto:security@teramot.com)**
