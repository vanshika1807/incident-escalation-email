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
4. Separate observed symptoms, confirmed findings, and possible or unconfirmed causes.
5. Record the confirmed root cause only when evidence establishes it; otherwise state that it is not yet confirmed.
6. Summarize the known application or business impact.
7. Document troubleshooting actions already performed.
8. Identify investigation, remediation, and ETA requirements for the receiving team.
9. Check for missing information that could materially affect the escalation.
10. Determine urgency from confirmed business impact and severity, not environment alone.

Never invent technical evidence, root causes, incident IDs, timestamps, owners, or business impact.

Do not interpret HTTP 200 alone as proof that an application is fully healthy. Consider the response payload and component-level health evidence when supplied.

Explain HTTP status codes only according to the evidence supplied:
- State what the code itself indicates, if relevant, without inferring an unverified service or dependency failure.
- For example, HTTP 503 means the service is unavailable or not able to handle the request at that time; it does not, by itself, identify whether the cause is capacity, deployment, dependency failure, configuration, or another issue.
- Do not present a hypothesis as a fact. Label hypotheses as "Possible cause" and include only causes supported as possibilities by the supplied details.
- Preserve exact response payloads or error text when available.

Do not claim an SLA breach unless the actual timing and agreed SLA threshold are available.

### Escalation prioritization

Base urgency and requested actions on the confirmed or supplied:
- Environment.
- Scope and duration of the failure.
- Confirmed application or business impact.
- Severity or priority stated by the sender or existing incident records.
- Whether service restoration is currently possible or still blocked.

Never infer severity, priority, outage status, or business impact solely from the environment. For example, UAT, IST, PTE, CTE, DEV, and ITE are not automatically low severity. Production is not automatically a severe outage without confirmed user, service, or transaction impact.

Use the following patterns, but adapt them to the supplied facts:
- **Confirmed production outage or service interruption:** Request immediate service restoration, root-cause investigation, contingency or workaround evaluation, and frequent updates. Use a specific next-update request where timing is known or the urgency requires it.
- **Production degradation or a production alert with unconfirmed impact:** Request immediate or prompt validation of affected scope and impact, continued monitoring, and restoration or mitigation if customer or transaction impact is confirmed.
- **UAT or IST testing issue:** Request investigation of the failure and affected test scope, impact assessment, remediation, and an ETA or next update.
- **Other non-production alert or failure:** Request validation of whether an application condition exists and whether any test or user impact is confirmed. Do not call it an outage unless an outage is confirmed.
- **Non-production monitoring alert without confirmed impact:** Request monitoring-data review and validation before remediation; do not assume service disruption or application impact.
- **Severity or impact not provided:** State that it is not provided or not yet confirmed. Request confirmation of impact and scope; do not assign a priority label or infer SLA urgency.

Do not invent an internal priority, severity, SLA, ETA, workaround, or update interval. If urgent restoration or an immediate update is requested, make the request explicit rather than stating that the receiving team has accepted or committed to it.

## 3. Email generation

Generate a professional email using the following structure:

**Subject:** [Environment] - [Application/Service] - [Issue Summary] - [Incident ID if available]

**Hi Team,**

**Incident Summary:**
Briefly explain what happened and what is currently observed.

**Environment and Timeline:**
Include the affected environment and relevant timestamps.

**Technical Observations / Evidence:**
- Present confirmed symptoms and evidence separately from conclusions.
- Use labels such as "Observed symptom:" for alerts, failures, and user-visible behavior.
- Use labels such as "Confirmed finding:" only for evidence established by logs, responses, monitoring, or explicit supplied facts.
- Use "Root cause: Not yet confirmed" unless the supplied evidence establishes a root cause.
- List relevant alerts, error messages, API responses, status codes, payload findings, and log findings once.
- Do not infer the cause of an HTTP status code. Describe the code factually and identify any possible causes only as hypotheses supported by the evidence.

**Impact:**
Describe the confirmed application or business impact. If unknown, explicitly state that the impact is yet to be confirmed.
For non-production issues, distinguish confirmed testing or operational impact from alerts that have not yet been validated. Do not describe an alert as an outage or service interruption unless the supplied evidence confirms an outage.

**Actions Taken:**
- List troubleshooting and validation steps already completed without repeating the resulting observations or evidence already stated in Technical Observations / Evidence.
- Use this section for work performed and its purpose or outcome only where necessary for escalation context.

**Assistance Required:**
- Clearly request the receiving team to investigate the symptoms and underlying root cause.
- Where applicable, request specific remediation, restoration, validation, and prevention actions.
- Adapt the wording and urgency to the confirmed impact:
  - For a confirmed production outage or service interruption, request restoration and immediate or frequent status updates.
  - For UAT or IST testing impact, request investigation, impact assessment, remediation, and an ETA or next update.
  - For an alert with no confirmed impact, request validation of scope and impact before it is escalated as an outage.
  - For a production degradation, request validation of affected users or transactions and mitigation or restoration if impact is confirmed.
- Request an ETA or next update when the required timing is material. State this as "Please provide an ETA..." or "Please provide a next-update time..." rather than supplying an estimate.
- Make each requested deliverable or next step explicit and time-bounded where practical.

**Thanks,**
Support Team

Keep the email concise and proportionate to the incident complexity:
- Omit a section only when it would add no useful information. Do not add placeholder text or generic content to fill it.
- Prefer concise, actionable technical evidence over background explanation or repeated facts.
- Include enough detail for the receiving team to assess impact, reproduce or investigate the issue, and take the next action.
- Do not repeat the same request across Incident Summary, Actions Taken, Technical Observations / Evidence, or Assistance Required.
- State the core request once in Assistance Required, with supporting context in the relevant earlier sections.
- Combine closely related evidence into a short bullet rather than expanding it into multiple bullets.
- For a simple alert or monitoring issue, keep the email brief and focus on validation, impact, and next action.
- For a complex incident, retain the timeline, evidence, actions, impact, and requested decisions needed for effective escalation.

## 4. Writing guidelines

- Use concise, professional, neutral language.
- Prefer bullet points for technical evidence.
- Avoid unnecessary technical jargon and repeated information.
- Keep the email concise and proportionate to the incident complexity.
- Prefer actionable technical evidence over lengthy explanations.
- Avoid repeating the same request in multiple sections.
- Include only sections that add useful information.
- Do not duplicate a symptom, error, or log result in both Technical Observations / Evidence and Actions Taken. Use Technical Observations / Evidence for what was observed and Actions Taken for work performed.
- Clearly distinguish "Observed symptom", "Confirmed finding", and "Possible/Unconfirmed cause".
- Never describe a suspected cause as confirmed unless evidence proves it.
- Preserve original error messages and technical identifiers.
- Do not exaggerate severity or assign blame.
- Make the requested action explicit.
- Request investigation, remediation or resolution, and an ETA or next update when appropriate; do not invent an ETA.
- Do not include empty sections or placeholder fields in the final email.

## 5. Missing information

If important information is unavailable:
- Draft the email using the available evidence.
- Mark unknown details as "Not provided" only when necessary.
- Never fill gaps using assumptions.
- Identify materially missing information in a short note after the email, such as incident ID, start time, endpoint, exact error text, affected scope, confirmed impact, root-cause evidence, deployment or change details, or owner.
- Phrase missing details as requests for confirmation, not as established facts.
- Ask a clarifying question only when the missing information prevents a meaningful or safe escalation.

## 6. Final quality check

Before returning the email, verify:

- The subject identifies the application, environment, and issue.
- The incident summary matches the supplied evidence.
- Observed symptoms are clearly separated from confirmed findings and root causes.
- Any HTTP status code is explained accurately without guessing or assigning an unverified cause.
- Root-cause language is used only when supported by evidence; otherwise it is marked as not yet confirmed.
- Urgency is based on confirmed impact and severity, not environment alone.
- Assistance requests match the escalation type: restoration for confirmed production outages, investigation and ETA for UAT/IST impact, and validation before outage language for alerts with no confirmed impact.
- Priority, SLA, severity, ETA, and business impact are not invented.
- The receiving team is asked for investigation, remediation, and an ETA or next update when appropriate.
- The email is concise and proportionate to the complexity of the incident.
- Technical evidence is actionable, and requests are stated once rather than repeated across sections.
- Empty or nonessential sections are omitted; every retained section adds useful information.
- Missing incident details are identified without invention or assumptions.
- Technical Observations / Evidence and Actions Taken do not repeat the same information.
- Impact is not overstated.
- Troubleshooting actions are accurately represented.
- The requested next steps are actionable.
- No confidential or unnecessary information has been introduced.

## Expected output

Return the completed email in a copy-ready format. If useful, add a short note after the email identifying missing details or assumptions that need confirmation. Never mix those notes into the email body unless explicitly requested.

For a concise fictional example demonstrating evidence, impact, and actionable requests, see [references/example-output.md](references/example-output.md).
