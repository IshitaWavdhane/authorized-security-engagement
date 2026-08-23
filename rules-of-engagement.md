# Authorized Security Lab — Rules of Engagement

## Written authorization

Lab owner: RabTech lab
Assessor: [Your name]
Approved assets:
- LAB-01 — Local training web app — 127.0.0.1:8080
- LAB-02 — Deliberately vulnerable VM — 192.168.56.20

Approval date: [Use the actual approved date]

## Permitted techniques

The following activities are permitted only against LAB-01 and LAB-02:

- Asset and service identification within the authorized lab
- Basic application and configuration inspection
- Validation of identified security weaknesses
- Authentication and authorization checks using designated test accounts
- Collection of minimal evidence needed to document findings
- Security finding documentation and risk assessment
- Remediation recommendations

Testing must remain within the authorized laboratory environment.

## Explicit exclusions

The following activities are prohibited:

- Denial-of-service testing
- Destructive payloads
- Persistence mechanisms
- Credential reuse outside designated test accounts
- Third-party targets
- Uncontrolled data extraction
- Testing systems not listed in the asset inventory
- Outbound traffic from LAB-02
- Third-party scanning from LAB-01

## Testing window and stop conditions

Testing start: [Approved date/time]
Testing end: [Approved date/time]

Emergency contact:
[Instructor/Lab owner name and approved contact method]

Rate limits:
Testing must remain within safe laboratory limits and must not
intentionally disrupt service availability.

Testing must stop immediately if:

- An unauthorized system is affected.
- Traffic leaves the authorized laboratory.
- Unexpected service disruption occurs.
- Real personal or sensitive information is discovered.
- Testing violates an asset-specific restriction.
- The lab owner or instructor requests that testing stop.

## Evidence handling

Only the minimum evidence necessary to support a finding will be collected.

Evidence will be limited to the authorized laboratory.

Secrets, passwords, tokens, and personal information will be redacted
before evidence is shared.

Evidence will be stored securely and will not be uploaded publicly
if it contains confidential information.

Evidence will be deleted after the assessment/reporting period according
to the lab owner's requirements.

## Reporting

For each finding, the report will include:

- Finding title
- Affected asset
- Severity
- Severity rationale
- Safe reproduction steps
- Security impact
- Supporting evidence
- Recommended remediation

Findings will be reported only for the authorized laboratory assets.