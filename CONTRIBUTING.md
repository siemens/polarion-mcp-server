<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Contributing

Thank you for helping other Polarion users connect their AI clients.

## What we accept here

- Corrections and improvements to the documentation
- Installation guides for further MCP clients (add `docs/installation-guides/install-<client>.md` and a row in its README)
- Updates when a client changes its configuration format

Product bugs and feature requests for the Polarion MCP server itself go through Siemens Support, not this repository.

## How to contribute

1. Fork the repository and create a branch from `main`.
2. Make your change. Never include real server names, tokens or customer data; use placeholders such as `<your-polarion-server>`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages, for example `docs(examples): add client X`.
4. Sign off your commits (`git commit -s`) to certify the [Developer Certificate of Origin](https://developercertificate.org/).
5. Open a pull request. CI checks licensing headers (REUSE) and Markdown, and scans for secrets.

## Licensing

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE). New files need an SPDX header or an entry in `REUSE.toml`.
