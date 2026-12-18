![dev.ucp.print Logo](../assets/agentic-print-industry-coalition.svg)

Agentic Print Industry Coalition is an global initiative developing specifications to support print procurement through the [Universal Commerce Protocol (UCP)](https://ucp.dev), enabling AI agents to discover, configure, and purchase print products.

The initiative brings together [Initiative Online Print](https://www.initiative-online-print.de), [bvdm](https://www.bvdm-online.de), [Intergraf](https://www.intergraf.eu), [VIGC](https://www.vigc.be), [PRINTING United Alliance](https://www.printing.org), [CIP4](https://www.cip4.org), [Association for PRINT Technologies](https://printtechnologies.org), [dpsuisse](https://dpsuisse.ch), and the [Ghent Workgroup](https://gwg.org).


> [!NOTE]
> **Relationship to UCP** dev.ucp.print is an independent, open initiative developing specifications to enable print procurement through the Universal Commerce Protocol (UCP). The initiative aims to contribute this work for integration into UCP but is not currently an official UCP project or sanctioned extension.


## Why print requires UCP extensions

The [Universal Commerce Protocol (UCP)](https://ucp.dev) provides an open framework for AI agents to discover and purchase products on behalf of users. However, print procurement introduces requirements that are not fully addressed by conventional e-commerce workflows.

Unlike products with predefined configurations and prices, print products are typically configured to order. Specifications such as dimensions, materials, color, quantity, and finishing determine what can be produced and at what price. Print production also requires additional workflows for submitting files, validating print readiness, and approving proofs before production.

Supporting these requirements within UCP calls for print-specific specifications that enable AI agents to understand a print provider's production capabilities, configure valid products, obtain accurate pricing, and manage print-specific order requirements.


## Two Specifications, One Goal

The initiative has established two teams working in parallel to develop complementary specifications for agentic print procurement: **Product Description** and **Checkout**.

### Team 1: Product Description

The Product Description team is developing a standardized approach for describing print products and their available configurations, enabling AI agents to discover and understand what print providers can produce.

The specification will build on existing industry standards, including [XJDF 2.2](https://www.cip4.org/print-automation/specifications), the CIP4 job data exchange format, and the [Periodic Table of Print & Graphic Elements (PTPGE)](https://ptpge.org), an open specification for describing and identifying print products.

While the product description specification may operate independently of the UCP Print Vertical, it will provide a common foundation for making print products discoverable and configurable by AI agents without requiring individual print providers to develop their own product terminology.

This work is being coordinated by the Product ID subcommittee of the [Ghent Workgroup](https://gwg.org), in collaboration with CIP4 and other industry participants.

### Team 2: Checkout

The Checkout team is developing print-specific extensions to the [Universal Commerce Protocol (UCP)](https://ucp.dev/latest/specification/overview/) to support the requirements of print procurement.

The approach builds on existing UCP capabilities for payment, delivery, discounts, and order status while addressing four additional requirements:

- **Print file submission:** Uploading files required for production.
- **Preflight and approval:** Supporting file validation, proofing, and print approval as distinct workflow steps.
- **Production terms:** Communicating print-specific production conditions, such as quantity tolerances.
- **Price confirmation:** Confirming the final price for the selected product configuration.

For integration with production workflows, the initiative recommends using the CIP4 Exchange Job Definition Format (XJDF).

## Project Status

The UCP Print Vertical is currently under development. The initiative is working toward initial specifications and a pilot implementation in the first quarter of 2027.

The specifications and technical approaches described here are subject to change as development and implementation testing progress.

## Contributing

The Agentic Print Industry Coalition welcomes both formal participation in the coalition and contributions from the broader technical community.

### Participation in the Coalition

Formal participation in the Agentic Print Industry Coalition is open to companies, industry associations, software providers, and other organizations interested in supporting the development of open specifications for agentic print procurement.

Participating organizations support the initiative through strategic direction, governance, funding, and coordination of technical development activities.

Organizations interested in participating in the coalition should contact [Yvonne Fischer](mailto:info@initiative-online-print.de).

### Contributing to Technical Projects

Our technical projects are open to contributions from the broader community. Formal participation in the coalition is not required to contribute.

We welcome developers, technical experts, print service providers, and other interested parties to engage in discussions, report issues, propose enhancements, and contribute to the development of specifications, software, documentation, and supporting resources.

### Start a Conversation

Before contributing to a technical project, we encourage you to start a conversation with us. Whether you are reporting an issue, proposing a feature, contributing an implementation, or asking a question, please reach out to the project maintainers or the community.

Your issue, proposal, or question may have already been addressed or discussed. Starting a conversation early helps avoid duplication of effort and ensures that contributions align with the project's scope and technical direction.

### GitHub Issues

GitHub Issues are used to report problems, propose enhancements, submit technical suggestions, and track actionable work within a project.

Opening an Issue, or participating in an existing Issue, is the expected first step before submitting a Pull Request.

### GitHub Discussions

GitHub Discussions provide a forum for open-ended conversation and collaborative exploration. Use Discussions to ask questions, introduce new ideas, explore technical approaches, develop proposals, and gather feedback before opening an Issue or submitting a Pull Request.

### Pull Requests

Before opening a Pull Request, please start a conversation with the project maintainers.

All Pull Requests should reference an existing Issue that describes the problem, enhancement, or proposed change being addressed. This helps ensure that contributions align with project goals and avoids unnecessary effort on work that may already be in progress or outside the project's scope.

### Contribution and Licensing Requirements

> [!IMPORTANT]
> **Interim Contribution and Licensing Notice**
>
> The Agentic Print Industry Coalition is an open initiative committed to the collaborative development and open publication of technical specifications, software, documentation, and supporting resources.
>
> While the Agentic Print Industry Coalition has not yet adopted a formal Contributor License Agreement (CLA) or project licensing policy, all contributions to its technical projects should be made with the understanding that these projects are intended to be released under open licensing terms and, where appropriate, contributed to the Universal Commerce Protocol (UCP) under the Apache License, Version 2.0.
>
> Contributors should only submit materials that they have the authority to make available under such terms.
>
> Contributions may be subject to additional licensing and Contributor License Agreement requirements once these policies have been formally adopted.