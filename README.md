# Incident Escalation Email Generator

A reusable AI skill that transforms unstructured application-support incident details into concise, professional, evidence-based escalation emails.

## Why this skill?

Application support engineers often spend valuable time converting alerts, logs, API failures, and troubleshooting notes into escalation emails.

This skill standardizes that process by helping engineers communicate:
- What happened.
- Which application and environment are affected.
- What technical evidence supports the incident.
- What troubleshooting has already been performed.
- What action is required from the receiving team.

## Key capabilities

- Incident information extraction.
- Technical evidence summarization.
- Separation of confirmed facts and assumptions.
- Application impact assessment.
- Structured escalation email generation.
- Missing information identification.
- Technical accuracy and hallucination checks.

## Example

### Input

```text
Application: Payment Gateway
Environment: UAT
Incident: API health check failing
Timestamp: 20 December 2026, 10:30 AM IST
Alert: Repeated API health-check failures in Splunk
HTTP Status: 503
Observation: Application endpoint is returning service unavailable.
Impact: UAT testing is affected.
Actions Taken:
- Checked Splunk logs.
- Validated API response.
- Confirmed repeated failures.
Request: Application team to investigate service availability.
```

### Expected output

**Subject:** UAT - Payment Gateway - API Health Check Failure

Hi Team,

**Incident Summary:**

We are observing repeated API health-check failures for the Payment Gateway application in the UAT environment.

**Environment and Timeline:**
- Environment: UAT
- Observed at: 20 December 2026, 10:30 AM IST

**Technical Observations / Evidence:**
- Splunk reports repeated API health-check failures.
- The application endpoint returns HTTP 503 (Service Unavailable).

**Impact:**

UAT testing is affected due to the API availability issue.

**Actions Taken:**
- Reviewed the relevant Splunk logs.
- Validated the API response.
- Confirmed repeated failures.

**Assistance Required:**

Requesting the application team to investigate the service availability issue and share their findings.

Thanks,  
Support Team

## Repository structure

```text
incident-escalation-email/
├── SKILL.md
└── README.md
```

## Installation and usage

1. Download or clone this repository.
2. Place the `incident-escalation-email` skill folder in the supported skills directory of your AI coding assistant.
3. Start a fresh conversation.
4. Provide incident details and request an escalation email.
5. Review the generated email and verify its technical accuracy.

The skill uses plain-English instructions in the open SKILL.md format and can be adapted for compatible AI development tools.

## Testing

Test the skill with different incident scenarios:
- API health-check failures.
- Post-deployment application failures.
- Repeated Splunk alerts and infrastructure errors.

Update SKILL.md whenever testing reveals a recurring issue in the generated output.

## Goal

Reduce repetitive email drafting, improve technical communication, and help application support teams produce consistent, evidence-based incident escalations.
