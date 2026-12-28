# IR-2026-1227 — HTML-based marketplace impersonation

**Date:** 2026-12-27 | **Scope:** Static analysis and incident triage | **Outcome:** Report submitted; no confirmed compromise.

## Executive summary
A purported customer on a freelance marketplace claimed to have purchased a service and supplied an HTML attachment as order details. The official order dashboard showed no matching order. Although the surrounding marketplace notification passed SPF, DKIM and DMARC, authenticated platform notifications do not establish the trustworthiness of user-generated content.

## Observations

| Evidence | Observation |
| --- | --- |
| Attachment | UTF-8 HTML, 4,473 bytes |
| Social engineering | Simulated order details and a call to action |
| External navigation | Logo and order-details button pointed to the same external destination |
| Automated behavior | JavaScript redirect after seven seconds |
| Credential collection | No credential form observed in the examined HTML; downstream destination not visited |

## Methodology
1. Compare the alleged transaction against the official account dashboard.
2. Review email authentication results, distinguishing sender authentication from message-content trust.
3. Preserve and identify the attachment; record its SHA-256 privately for evidence integrity.
4. Examine the HTML as text without rendering it or contacting the destination.
5. Separate observed facts from inferred attacker objectives.
6. Report the suspicious interaction through the platform's official reporting mechanism.

Analysis and documentation were AI-assisted. This is a personal case study, not a production SOC engagement.

## Findings and response
The mismatch with the official dashboard and external navigation support the assessment of a deceptive order lure. Possible downstream credential phishing is an inference, not a verified finding. No evidence of credential submission, account takeover or compromise was established within the scope of this analysis.

The platform confirmed receipt of the report. Subsequent moderation and disposition remain unknown.

## Lessons and defensive recommendations
- Verify transactions independently, using the official dashboard rather than supplied links.
- Do not open or render untrusted HTML attachments during initial triage.
- Treat authentication and content trust as separate signals.
- Preserve evidence privately and report via established channels.
- Document what was observed, what was inferred, and what could not be verified.

## Publication scope
This sanitized write-up omits account identifiers, the marketplace brand, private URLs, external domains, message identifiers, the original attachment and the exact file hash.
