# OV Security Operations Dashboard

A single-file, self-contained security operations dashboard tailored to
**Olympus Ventures'** environment:

- **Stack:** Microsoft 365, Entra ID, Defender for Endpoint (+ Vulnerability
  Management / TVM), Defender for Office 365, Intune, with managed-IT partner
  **Netrio**.
- **Sites:** Minneapolis (CT) and Naples (ET).
- **Model:** the P1–P4 vulnerability priority scheme and MITRE ATT&CK mapping
  used by OV's security skills.

## Panels

| Panel | Feeds from |
|-------|-----------|
| Threat-level posture banner | analyst rollup |
| KPI row (P1 vulns, incidents, phishing, patch %, MFA %, endpoints) | mixed |
| Vulnerability & patch posture (P1–P4, KEV, EOL) | Defender TVM |
| Fleet patch-compliance trend | Intune update rings |
| Email threats (verdict donut, BEC attempts) | Defender for O365 |
| Identity & access (MFA, risky sign-ins, impossible travel, admins) | Entra ID |
| Endpoint fleet by site | Defender for Endpoint |
| Active incident queue (ATT&CK-mapped) | M365 Defender incidents |
| Netrio change-request handoffs | change log |
| Executive digest (plain-English view for Matt & Jeremy) | analyst rollup |

## Usage

Open `index.html` in any browser — no build step, no external dependencies
(only Google Fonts). Controls:

- **Office filter** — All sites / Minneapolis / Naples
- **View mode** — Operations (analyst) / Executive (leadership digest)
- **Theme** — light / dark, and follows the OS setting by default

## Data

The figures shipped in the file are **representative sample data** for layout
and stakeholder review. To make it operational, wire each panel to live data
via the Microsoft 365 connector or a scheduled export:

- Defender TVM → vulnerability counts, KEV, EOL software
- Entra ID sign-in & audit logs → identity panel
- Defender for Office 365 (Threat Explorer) → email threats
- Defender for Endpoint → device inventory / health
- Intune → patch-compliance trend

Replace the `DATA`, `SEG`, `OFFICE`, and inline panel values in `index.html`
with connector output.
