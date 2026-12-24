# Contributing to 86HC Compliance Open Source

Thank you for contributing to the **`86hc-compliance`** organization, maintained by **HC BUSINESS LIMITED** (`CR No. 2442486` · `BRN/UBI 66820292` · Licensed TCSP `TC006431`).

## How to Contribute

1. **Fork and branch**: Fork the target repository and create a descriptive branch from `main` (for example, `fix/brn-validation` or `docs/update-schema`).
2. **Keep changes focused**: Submit one logical change per pull request with a clear description of why the change is needed.
3. **Run local tests**: Ensure existing test suites, linters, and build checks pass before opening a pull request.
4. **Licence agreement**: By submitting a contribution, you agree that it may be distributed under the repository's MIT Licence (or applicable dataset licence such as `CC BY 4.0`).

## Hong Kong Statutory Data Accuracy

When updating datasets, documentation, validators, or API integrations, please observe these statutory invariants:

- **Companies Registry Number (`CR No.`) vs Business Registration Number (`BRN/UBI`)**:
  - Under Hong Kong's Unique Business Identifier (UBI) regime effective **27 December 2023**, the 7-digit `CR No.` stopped at **`3352767`** (26 December 2023).
  - Companies incorporated on or after 27 December 2023 are identified solely by their **8-digit `BRN/UBI`** (Cap. 310), which is also the Foreign TIN for IRS `Form W-8BEN-E`.
  - Never treat a `CR No.` as a tax ID or place an 8-digit `BRN/UBI` into a `cr_no` field.
- **Official terminology**: Use Hong Kong statutory terminology under the Companies Ordinance (Cap. 622), Business Registration Ordinance (Cap. 310), and AMLO (Cap. 615). Use Hong Kong Oxford English spelling (`licence`, `organization`, `programme`, `centre`, `enquiry`) in English documentation.
- **Verifiable sources only**: Cite official Hong Kong SAR Government sources, bank tariff schedules, or authentic Companies Registry (ICRIS) document references. Do not fabricate filing codes, barcodes, or legal forms.

## Security & Privacy

- Never commit secrets, API keys (`hkq_live_...`), OAuth tokens, `.env` files, or private customer records / PII.
- Report security issues privately per [SECURITY.md](./SECURITY.md) rather than opening a public issue.

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md).
