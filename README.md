# health-dashboard
Personal Longitudinal Health Dashboard
# Personal Longitudinal Health Dashboard

A self-hosted personal health dashboard for a single patient (the operator/developer). Aggregates the operator's own health data from multiple first-party sources into a private TimescaleDB instance and visualizes longitudinal trends in Grafana.

This repository describes the application registered with Epic at App ID 54026 and serves as the public documentation referenced in the Epic developer profile.

## What it does

- Pulls the operator's Mayo Clinic encounter records and radiology report narratives via SMART-on-FHIR.
- Aggregates that clinical data with Apple Health (HealthKit), Withings devices, Peloton workouts, and externally-sourced laboratory results.
- Stores everything in a private TimescaleDB instance running on the operator's home Synology NAS.
- Visualizes trends in Grafana — labs over time, cardiometabolic dynamics, exercise dose-response, sleep quality, and longitudinal correlation work.

## What it is not

- It is not a multi-user application. There is exactly one user, who is also the developer and the patient.
- It is not a clinical decision support tool. It is a personal data visualization tool.
- It is not a SaaS, hosted service, or commercial product. It runs entirely on hardware the operator owns.
- It does not transmit, sell, syndicate, or share any health data with third parties.

## Architecture

| Layer | Where it runs | Purpose |
|---|---|---|
| Postgres + TimescaleDB | Synology DS912+ (Docker) | Primary store; metric and event hypertables |
| Grafana | Synology DS912+ (Docker) | Visualization dashboards |
| Ingestion workers (FastAPI) | Mac mini M4 Pro (launchd) | Pulls each source on a schedule, normalizes, upserts |
| Apple Health Auto Export endpoint | Mac mini, exposed via Tailscale | Receives iOS HealthKit JSON pushes |
| Mayo SMART-on-FHIR OAuth callback | Mac mini, exposed via Cloudflare Tunnel at `health.poseymail.com` | Path-restricted to `/oauth/mayo-fhir/*`; no other routes are public |

All ingestion is read-only with respect to source systems. The application never writes back to MyChart, Apple Health, Withings, Peloton, or any external API.

## Data sources and authorization

| Source | Access mechanism | Authorization owner |
|---|---|---|
| Mayo Clinic | SMART-on-FHIR / MyChart | Patient (this Epic app) |
| Apple Health | HealthKit export + Health Auto Export iOS app | Patient (Apple ID) |
| Withings | Withings Public API | Patient (Withings account) |
| Peloton | Peloton internal API (Auth0 PKCE) | Patient (Peloton account) |
| External labs | Manual export by the patient | Patient |

Each source's credentials and tokens are owned and controlled by the patient/operator. No service account, shared credential, or organizational tenant is involved.

## SMART-on-FHIR scopes (Mayo)

The application requests scopes necessary to read the patient's own:

- Encounter (Patient Chart)
- Observation (Labs, Vital Signs, Social History, Core Characteristics, SDOH Assessments)
- DiagnosticReport (Results)
- DocumentReference (Clinical Notes, Radiology Results, External CCDA, Generated CDAs)
- Binary (Clinical Notes, Clinical References, Radiology Results, Labs, External CCDA, Generated CDAs) — for full-text radiology narrative resolution
- MedicationRequest (Signed Medication Order)
- Condition (Problems, Health Concerns)
- AllergyIntolerance (Patient Chart)
- Immunization (Patient Chart)
- Procedure (Surgeries, Orders, Patient-Reported Surgical History)
- Patient (Demographics)

All scopes are `patient/<Resource>.read` or `patient/<Resource>.search`. No write scopes are requested.

## Security posture

- All ingestion services bind to the LAN or Tailscale interface; they are not addressable from the public internet.
- The single public endpoint is `https://health.poseymail.com/oauth/mayo-fhir/callback`. It is fronted by Cloudflare Tunnel with a path restriction that 404s every URL except the OAuth callback path. The FastAPI ingestion service's `/admin`, `/ingest`, and `/healthz` routes remain LAN/Tailscale-only.
- OAuth refresh tokens are stored in a JSON file on the Mac mini at `ingest/state/mayo_fhir_token.json`, with file-system permissions restricted to the operator's user account.
- The application does not implement user accounts, sign-up flows, or any UI surface that exposes patient data to anyone other than the operator.

## Terms of Use

See [TERMS.md](./TERMS.md).

## Contact

terryposey@gmail.com
