# Automated EDR Incident Response & Human-in-the-Loop SOAR

An automated endpoint detection and incident response pipeline integrating LimaCharlie EDR, Make.com, Slack, Gmail, and a custom analyst decision portal.

## Project Overview

Security Operations Centers (SOCs) often deal with alert fatigue and delays in responding to security incidents. This project explores how security response workflows can be automated while retaining human oversight over critical containment decisions.

I built a cloud-based incident response workflow that detects suspicious credential-dumping activity on a monitored Windows Server endpoint, enriches the resulting alert, notifies security analysts through Slack and email, and enables an analyst to approve or decline automated endpoint isolation.

## Key Capabilities

- Endpoint threat detection using LimaCharlie EDR.
- Custom Detection & Response (D&R) rule configuration.
- Webhook-based security alert ingestion.
- Automated alert enrichment and notification.
- Multi-channel alert delivery through Slack and Gmail.
- Custom HTML-based analyst decision interface.
- Human-approved endpoint isolation through the LimaCharlie REST API.
- Automated escalation when containment is declined.

## Architecture

![SOAR Architecture](docs/architecture.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Windows Server test environment |
| LimaCharlie | Endpoint detection and response |
| Make.com | SOAR workflow automation |
| Slack | Security alerting and communication |
| Gmail | Email notifications |
| HTML/CSS | Analyst decision interface |
| REST API | Automated endpoint isolation |

## Incident Response Workflow

1. A controlled LaZagne test is executed on the monitored Windows endpoint.
2. LimaCharlie evaluates endpoint telemetry against the configured detection rule.
3. A matching detection event triggers a webhook to Make.com.
4. Make.com extracts relevant forensic information and sends notifications to Slack and Gmail.
5. The analyst reviews the alert and submits a containment decision.
6. Make.com evaluates the decision:
   - **YES:** Calls the LimaCharlie isolation API.
   - **NO:** Leaves the endpoint online and sends an escalation notification.

## Validation

The workflow was tested through controlled lab simulations.

- Detection event generation: Verified.
- Slack notification delivery: Verified.
- Gmail notification delivery: Verified.
- Approved isolation workflow: Verified.
- Declined isolation and escalation workflow: Verified.

## Security Considerations

All credentials, API tokens, webhook URLs, sensor identifiers, and sensitive environment information have been excluded from this public repository.

## Future Improvements

- Dynamic host and sensor identification.
- Threat intelligence enrichment.
- Incident case management integration.
- Improved analyst authentication and decision auditing.

## Lessons Learned

This project provided practical experience with endpoint telemetry, detection engineering, webhook integrations, REST APIs, workflow automation, and human-in-the-loop incident response.

## Disclaimer

This project was developed in a controlled lab environment for educational purposes. All testing was performed on an authorized endpoint.
