# Juice Shop Remediation

Fixes for 2 of the 3 vulnerabilities verified in an earlier Juice Shop assessment, with before/after evidence showing each exploit no longer works.

## Contents

- [Remediation.md](Remediation.md): code changes, explanations, and before/after evidence for each fix

## Fixed

- SQL injection login bypass
- DOM-based XSS in the search URL

## Related Work

- [juice-shop-attack-surface](https://github.com/aleezakhannn/juice-shop-attack-surface): attack surface mapping
- [juice-shop-verified-findings](https://github.com/aleezakhannn/juice-shop-verified-findings): original vulnerability verification
- [juice-shop-iso27001-risk-register](https://github.com/aleezakhannn/juice-shop-iso27001-risk-register): ISO 27001 control mapping

## Scope

Own lab only. Fixes applied to a local source build of OWASP Juice Shop, run via npm instead of the prebuilt Docker image so the code could be edited.