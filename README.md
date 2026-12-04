# Charles Favour

Building practical developer tools and exploring how software systems fit together.

[Projects](https://github.com/charlesfavourx?tab=repositories) · [Contract Sentinel](https://github.com/charlesfavourx/contract-sentinel)

## Featured project

### [Contract Sentinel](https://github.com/charlesfavourx/contract-sentinel)

A Python command-line tool that helps API maintainers spot compatibility regressions between OpenAPI specifications before releasing changes.

- **Directional analysis:** checks request inputs and response outputs against different compatibility rules.
- **Schema traversal:** handles nested objects, arrays, and recursive local references.
- **Release workflows:** produces text, JSON, and Markdown reports with configurable CI exit policies.
- **Engineering foundation:** 13 initial regression tests, example specifications, documentation, and a Python version matrix in GitHub Actions.

**Status:** early-stage open source. The supported checks and known limitations are documented in the repository.

```sh
git clone https://github.com/charlesfavourx/contract-sentinel.git
cd contract-sentinel
python -m contract_sentinel examples/before.json examples/after.json --format markdown
```

The example intentionally demonstrates a breaking response enum change and exits with status 1.

## What I’m working on

- API contracts, compatibility checks, and developer experience.
- Python command-line tools, regression tests, and useful technical documentation.
- Learning from open-source projects and contributing focused, reproducible improvements.
- Exploring Web3 and agent tooling through hands-on projects.

## How I build

Start with a concrete problem, ship a usable first version, document its boundaries, and improve it with tests and feedback.

## Open-source interests

Interested in documentation improvements, minimal bug reproductions, regression tests, and API tooling. For Contract Sentinel feedback or collaboration, [open an issue](https://github.com/charlesfavourx/contract-sentinel/issues).
