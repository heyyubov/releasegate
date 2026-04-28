# ReleaseGate

ReleaseGate is a CBAM pre-clearance control system for EU importers.

It is being built around one operational control point: shipment release before customs broker filing.

ReleaseGate is designed to evaluate whether a shipment can move forward by checking:
- CBAM scope
- evidence completeness
- authorization status
- release eligibility

Current product direction:
- shipment intake
- release / hold / escalate workflow
- audit-ready evidence handling
- broker-side release verification

Why this matters:
- customs friction starts before filing, not after reporting
- threshold tracking breaks when it lives in spreadsheets
- missing evidence should block movement, not create a later clean-up exercise

This repository is intentionally minimal and public-safe.

The production product, interface, and internal control logic are under private development.

For early access or partnership inquiries:
- founder contact available on request
