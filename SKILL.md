---
name: incident-escalation-email
description: Converts raw application-support incident details into concise, professional, evidence-based escalation emails. Use when a support engineer needs to draft, write, prepare, or improve an email for application failures, Splunk alerts, API errors, health-check failures, deployment issues, infrastructure problems, or incident investigations. Accepts unstructured notes, logs, timestamps, environment details, business impact, and troubleshooting actions.
---

# Incident Escalation Email Generator

## Purpose

Help application support engineers transform unstructured incident information into clear, technically accurate, actionable escalation emails.

The email should allow the receiving team to understand the issue, review supporting evidence, assess its impact, and identify the next action without unnecessary back-and-forth communication.

## 1. Input handling

Accept incident information in any format, including:
- Application and service names.
- Environment (DEV, CTE, ITE, UAT, IST, PTE).
- Incident date and timestamps.
- Splunk alert names and log excerpts.
- API endpoints, HTTP status codes, and response payloads.
- Deployment or release information.
- Application or business impact.
- Troubleshooting and validation steps.
- ServiceNow incident or request numbers.
- Escalation recipient or responsible support team.

Do not require all fields to be provided. Work with the available information.

## 2. Analysis workflow

Follow these steps before drafting the email:

1. Identify the primary incident and affected application or service.
2. Extract relevant technical evidence from the supplied information.
3. Identify the affected environment and timeline.
4. Separate confirmed observations from assumptions and possible causes.
5. Summarize the known application or business impact.
6. Document troubleshooting actions already performed.
7. Identify the investigation or assistance required from the receiving team.
8. Check for missing information that could materially affect the escalation.

Never invent technical evidence, root causes, incident IDs, timestamps, owners, or business impact.

Do not interpret HTTP 200 alone as proof that an application is fully healthy. Consider the response payload and component-level health evidence when supplied.

Do not claim an SLA breach unless the actual timing and agreed SLA threshold are available.

## 3. Email generation

Generate a professional email using the following structure:

**Subject:** [Environment] - [Application/Service] - [Issue Summary] - [Incident ID if available]

**Hi Team,**

**Incident Summary:**
Briefly explain what happened and what is currently observed.

**Environment and Timeline:**
Include the affected environment and relevant timestamps.

**Technical Observations / Evidence:**
List relevant alerts, error messages, API responses, status codes, and log findings.

**Impact:**
Describe the confirmed application or business impact. If unknown, explicitly state that the impact is yet to be confirmed.

**Actions Taken:**
List troubleshooting and validation steps already completed.

**Assistance Required:**
Clearly explain what the receiving team is expected to investigate, validate, or resolve.

**Thanks,**
Support Team

## 4. Writing guidelines

- Use concise, professional, neutral language.
- Prefer bullet points for technical evidence.
- Avoid unnecessary technical jargon and repeated information.
- Preserve original error messages and technical identifiers.
- Do not exaggerate severity or assign blame.
- Make the requested action explicit.
- Do not include empty sections or placeholder fields in the final email.

## 5. Missing information

If important information is unavailable:
- Draft the email using the available evidence.
- Mark unknown details as "Not provided" only when necessary.
- Never fill gaps using assumptions.
- Ask a clarifying question only when the missing information prevents a meaningful or safe escalation.

## 6. Final quality check

Before returning the email, verify:

- The subject identifies the application, environment, and issue.
- The incident summary matches the supplied evidence.
- Facts and hypotheses are clearly distinguished.
- Impact is not overstated.
- Troubleshooting actions are accurately represented.
- The requested next steps are actionable.
- No confidential or unnecessary information has been introduced.

## Expected output

Return the completed email in a copy-ready format. If useful, add a short note after the email identifying missing details or assumptions that need confirmation. Never mix those notes into the email body unless explicitly requested.
