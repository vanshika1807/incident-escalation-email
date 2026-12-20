# Example Incident Escalation Email

The application, incident details, timestamps, and evidence below are fictional.

## Example incident details

- Application: Northstar Billing API
- Environment: UAT
- Time: 20 Dec 2026, 14:05–14:17 UTC
- Observation: `GET /health` returned HTTP 500 with response text `Internal Server Error`.
- Impact: One UAT checkout test was blocked during this period; no production impact was reported.
- Actions: Reviewed the Grafana service dashboard and application logs.
- Root cause: Unknown.

## Copy-ready email

**Subject:** UAT - Northstar Billing API - Health-check returning HTTP 500

Hi Team,

**Incident Summary:**  
The Northstar Billing API health-check returned HTTP 500 in UAT for approximately 12 minutes.

**Environment and Timeline:**
- UAT, 20 Dec 2026, 14:05–14:17 UTC

**Technical Observations / Evidence:**
- Observed symptom: `GET /health` returned HTTP 500 with response text `Internal Server Error`. The status indicates a server-side error; it does not identify the underlying cause.
- Root cause: Not yet confirmed.

**Impact:**  
One UAT checkout test was blocked during the reported period. No production impact was reported.

**Actions Taken:**
- Reviewed the Grafana service dashboard and application logs.

**Assistance Required:**  
Please investigate the health-check failures, confirm the affected UAT scope and root cause, and advise on any required remediation. Please provide an ETA or next-update time.

Thanks,  
Support Team
