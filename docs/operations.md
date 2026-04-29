# Operations

These notes capture the practical work needed to run, maintain, or modernize the repository from its current state.

## Local Operation

- Install the JavaScript runtime required by the app subdirectory
- Install dependencies where package metadata is available
- Use local placeholder configuration for app and contract settings
- Run only against local development data
- Review healthcare privacy assumptions before any external demo

## Validation

- Run available app tests after dependency installation
- Exercise doctor and patient flows with fake data only
- Test contracts on a local chain

## Maintenance Notes

- Keep healthcare examples synthetic
- Document contract and app setup separately
- Review auth and access control before any public demo

## Operational Risks

- Not suitable for real patient data without privacy, compliance, and security review
- Smart contract access models do not replace healthcare policy and consent design
- Modern deployment would need audited authentication, authorization, and data retention controls


