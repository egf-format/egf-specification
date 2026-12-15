# Educational Game Format (EGF)

## Overview

The Educational Game Format (EGF) is an open file format for representing and packaging educational games using a scene-based model.

An educator can create a game in an EGF Editor and share a single `.egf` file with learners, who can then play it using any conforming EGF Reader that supports the features used by the game.

The file is a ZIP archive containing XML documents and resources such as images, audio and video.

Hervé Yvis created EGF in 2025. The first specification was published on November 25, 2025.

## Published Specifications

| Edition | Status | Format version in the EGF Core File |
| --- | --- | --- |
| [EGF 1.1.1](https://www.egf-format.org/specifications/1.1.1/) | Current | `1.1` |
| [EGF 1.1](https://www.egf-format.org/specifications/1.1/) | Previous | `1.1` |
| [EGF 1.0](https://www.egf-format.org/specifications/1.0/) | Previous | `1.0` |

Edition 1.1.1 updated the specification license. The technical requirements remain unchanged from edition 1.1.

## Development and Governance

This repository supports the collaborative development and maintenance of the EGF specification.

The EGF Working Group defines the format and the conformance criteria for EGF Packages, EGF Readers and EGF Editors, with the goal of interoperability across independent implementations.

The [Scope](02-scope.md) defines the boundaries of the Working Group's activities.

EGF is an independent project that uses the Joint Development Foundation's [Community Specification 1.0](https://github.com/CommunitySpecification/Community_Specification) framework.

Hervé Yvis is the founding Maintainer and initial Specification Editor.

## Contributing

Educators, developers, researchers, organizations and other interested parties are welcome to participate. Contributions can include feature proposals, editorial corrections, interoperability reports and conformance test cases.

Before contributing, read the [Contributor License Agreement](00-contributor-license-agreement.md), [Contribution Policy](06-contributing.md), [Governance Policy](05-governance.md) and [Code of Conduct](08-code-of-conduct.md).

Contributors must be covered by a signed Contributor License Agreement (CLA).

[CLA Assistant](https://cla-assistant.io/) automatically verifies the CLA status of pull requests and provides signing instructions when necessary. The CLA check must pass before a pull request can be merged.

- **Report an interoperability issue.** Open a [GitHub issue](https://github.com/egf-format/egf-specification/issues) with the EGF version, the tools and versions you tested, what you expected and what happened. Include a small example package if possible.
- **Propose a change.** Start a [discussion in GitHub Issues](https://github.com/egf-format/egf-specification/issues) before drafting a substantial change. Identify the relevant section, explain the use case and describe the impact on existing games and implementations.
- **Submit wording.** Open a pull request targeting the `main` branch of `egf-format/egf-specification` and link the related issue.

## Licensing

The [Community Specification License 1.0](01-community-specification-license-v1.md) applies to specifications developed through this process. Source code and sample code are covered by the MIT License unless otherwise marked. See [Licenses](04-license.md) for details.

EGF 1.0, 1.1 and 1.1.1 are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). For EGF 1.0 and 1.1, the [EGF Specification License 1.0](https://www.egf-format.org/legal_notices/egf_specification_license_1_0/) is also available as an alternative.

## Contact

For questions about EGF, participation in the Working Group or the Contributor License Agreement, email <contact@egf-format.org>.

To report a violation of the [Code of Conduct](08-code-of-conduct.md), use the contact listed in [Notices](03-notices.md#code-of-conduct).
