<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Legal: One place for the licence, notices and policies used across HiTechCloud projects"></p>

# HiTechCloud Legal

**English** · [Tiếng Việt](README.vi.md)

This repository is the central source of legal documents for HiTechCloud websites, products and repositories, kept by Pho Tue SoftWare And Technology Solutions Joint Stock Company. Developers link to the documents here instead of copying and changing them. This page is a guide only: **the text of [LICENSE](LICENSE) and [NOTICE](NOTICE) prevails**.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/legal-en.pptx), [PDF](docs/presentation/legal-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What you will find here: Default licence; Commercial rights; Legal notice; Security policy; Contribution rules; File integrity"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Look for LICENSE → It has one → It has none → Commercial use"></p>

## Find a document

| Question | Document |
|---|---|
| What may I do with a HiTechCloud repository that has no LICENSE file? | [LICENSE](LICENSE), explained in [docs/licensing.md](docs/licensing.md) |
| I want to use it commercially | [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) |
| Who owns the content, which trademarks are mentioned? | [NOTICE](NOTICE), [docs/legal-notice.md](docs/legal-notice.md) |
| Company name, tax code, address, contacts | [README-LICENSE.md](README-LICENSE.md#company-information) |
| How do I report a security problem? | [SECURITY.md](SECURITY.md) |
| How do I propose a change? | [CONTRIBUTING.md](CONTRIBUTING.md), [docs/pull-requests.md](docs/pull-requests.md) |
| How is this repository maintained? | [docs/maintenance.md](docs/maintenance.md) |

## Default licence rule

If a repository of the copyright holder has its own LICENSE file, that file governs it. If it has none, [LICENSE](LICENSE) in this repository applies. The full rule and the examples of permitted and restricted use are in [README-LICENSE.md](README-LICENSE.md#licensing-model).

## For developers

- Reference the documents from this repository and use the version on the `main` branch.
- Keep file names, addresses and titles as they are unless a change is approved.
- Do not copy and modify legal documents inside application repositories.
- Do not change legal wording without approval from the legal or management team.

## File integrity

`sha256-checksums.txt` lists the SHA-256 of every file. The [verify-sha256](.github/workflows/verify-sha256.yml) workflow compares it with the repository on each pull request and updates it after a push to `main`. To check a copy yourself:

```bash
sha256sum -c sha256-checksums.txt
```

## Copyright

Copyright (c) 2026 Pho Tue SoftWare And Technology Solutions Joint Stock Company (including the HiTechCloud brand). Source available under [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Commercial licence](COMMERCIAL-LICENSE.md) · [Notices](NOTICE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
