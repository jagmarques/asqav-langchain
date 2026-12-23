# Changelog

Notable changes to asqav-langchain. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0]

First release.

### Added
- `AsqavCallbackHandler`: a LangChain and LangGraph callback handler that signs
  `tool:start`, `tool:end` and `tool:error` events through the Asqav SDK
  (fail-open).
- Tag-gated PyPI publish workflow using OIDC trusted publishing.
- Pull-request CI that runs the test suite and a `python -m build` plus
  `twine check` dry run.

### Changed
- Pinned the `asqav` SDK dependency to the 0.10 line (`asqav>=0.10.10,<0.11.0`).
