# Tonye Trust Bank Ltd. - Cybersecurity Assessment

**Student:** GBERE UNCLESAM CHITURU
**Student ID:** R2630055001593
**Instructor:** NYEKWERE TAMUNOTONYE TOM
**Assessment Date:** 11 November 2026
**Type:** Preliminary scenario-based assessment

## Executive Summary
Qualitative review of security objectives, scenario-based risks, control gaps, data protection, network segmentation and prioritized improvements for Tonye Trust Bank Ltd.

Key concerns:
- Customer data exposed via submission to a public AI service
- Unauthorized access or changes to sensitive systems
- Operational disruption of banking services

## Key Findings

### 1. Highest Risk - Customer Data + Public AI
Employee copied customer information into a public AI service.
Retention and third-party access unknown.
**Risk: High**

### 2. Authorization Boundary
Internal file server was authorized. A second server appeared reachable.
**Action taken:** Stop. Do not log in, scan, or retrieve files without written authorization.
Reachability is NOT permission.

### 3. Authentication Services
MFA coverage and privileged access not described.
**Risk: High** - credential theft could allow attacker sign-in as admin.

### 4. Network Segmentation
Guest, Staff, Server, Backup, DMZ and Admin networks must be separated with VLANs + firewall rules, default deny between zones.

## Recommendations
- AI / Data Policy + staff training + DLP for BVN / account numbers
- Role-based access, least privilege, regular access reviews
- MFA for remote / privileged access
- Centralized logging and monitoring
- Encrypt sensitive data in storage and transit
- Document rules of engagement and scope changes in writing

## Full Report
See PDF: Tonye_Trust_Bank_Cybersecurity_Assessment.pdf

> Note: Fictional academic case. Not an actual bank audit.
