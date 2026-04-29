# Product Notes

The strongest product framing is consent infrastructure for medical records: a patient understands who can access what, and a provider gets only the access needed.

## User Journeys

- Patient grants a doctor access to relevant record data
- Doctor requests or reviews permitted records
- Access state is reviewed or revoked

## Functional Requirements

- Represent patient and doctor roles
- Track access rights and consent decisions
- Keep record access state understandable

## Constraints

- Healthcare data is high-risk and regulated
- Blockchain immutability conflicts with many data-retention expectations
- Identity proofing is essential for real use

## Roadmap Ideas

- Move sensitive data off-chain with explicit consent audit logs
- Add role and policy tests
- Document privacy and compliance assumptions


