# Terms of Use — Personal Longitudinal Health Dashboard

**Effective date:** 2026-05-03
**Application name:** Personal Longitudinal Health Dashboard
**Operator:** Terry W. Posey, Jr. ("Operator")
**Contact:** terryposey@gmail.com

## 1. Scope and Single-User Nature

The Personal Longitudinal Health Dashboard (the "Application") is a **single-user, self-hosted** software application built and operated by the Operator for the Operator's own personal use. The Operator is both the developer of the Application and the sole patient whose health data the Application accesses, processes, and visualizes. The Application is **not offered to, marketed to, or made available to any other person, entity, or institution.**

## 2. Data Sources

The Application ingests data from the following sources, each authorized individually by the Operator using credentials and tokens that the Operator owns and controls:

- **Mayo Clinic** patient health record, accessed via SMART-on-FHIR using the Operator's MyChart account (this Epic application).
- Apple Health (HealthKit), via the Apple Health Records export and the Health Auto Export iOS application.
- Withings devices (scale, ECG, blood pressure cuff), via the Withings public API and the Operator's personal Withings account.
- Peloton workout history, via the Peloton API and the Operator's personal Peloton account.
- External laboratory results manually exported by the Operator from third-party portals.

## 3. Data Use, Storage, and Transmission

All data ingested by the Application is:

- Stored exclusively on hardware physically owned and operated by the Operator (a personal Mac mini and a personal Synology Network Attached Storage device located at the Operator's residence).
- Accessed exclusively by the Operator.
- **Not transmitted, sold, shared, licensed, syndicated, or otherwise disclosed to any third party, advertiser, broker, analytics provider, or AI training pipeline.**
- Not used for commercial purposes, research involving any other human subject, or any purpose other than the Operator's own personal review of the Operator's own health information.

The Application does not implement multi-tenancy, account creation for additional users, public endpoints exposing patient data, or any data-sharing functionality with external parties.

## 4. Network and Security Posture

- The Application's ingestion services are bound to the Operator's local network and a private Tailscale overlay network. They are not addressable from the public internet.
- A single, narrowly scoped public HTTPS endpoint (`https://health.poseymail.com/oauth/mayo-fhir/callback`) exists solely to receive the SMART-on-FHIR OAuth authorization redirect from Epic. This endpoint is fronted by Cloudflare Tunnel and is path-restricted; no other application routes are reachable through it.
- Long-lived OAuth tokens and other credentials are stored on the Operator's local infrastructure with filesystem-level access restricted to the Operator's user account.
- The Operator implements reasonable administrative, technical, and physical safeguards consistent with the single-user, self-hosted nature of the Application.

## 5. Read-Only Access; Minimum Necessary Scopes

The Application requests only the SMART-on-FHIR scopes necessary to read encounter records, observations, diagnostic reports, document references, binary narratives, and related resources for the Operator's own chart. The Application does not write to, modify, or transmit data back to any FHIR server, electronic health record, payer system, or other third-party system.

## 6. No Medical Advice; No Clinical Decision Support

The Application is a personal data visualization tool. It is not a medical device, does not provide clinical decision support, and does not offer or substitute for medical advice, diagnosis, or treatment. The Operator does not rely on the Application for clinical decision-making and uses it solely for personal review of the Operator's own health history.

## 7. No Third-Party Users

Because the Application has no other users, there are no third-party rights, licenses, accounts, support obligations, service-level commitments, or warranties to any third party arising from the Application.

## 8. Compliance Posture

The Application is operated as a personal use of the Operator's own protected health information. The Operator is the sole data subject and the sole party with access to the data, and the Operator consents to the data flows described in these Terms by virtue of operating the Application.

## 9. Modification and Termination

The Operator may modify or discontinue the Application at any time and for any reason. The Operator may revoke the SMART-on-FHIR authorization granted to this application directly through MyChart or Mayo's patient portal at any time, which will terminate the Application's ability to retrieve new data from Mayo Clinic.

## 10. Contact

Questions about these Terms or the Application may be directed to the Operator at the email address above.
