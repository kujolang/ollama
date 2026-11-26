# Changelog

## Unreleased

- Scope cloud credentials across the native and OpenAI-compatible clients, validate endpoints, disable redirects, and bound native responses.
- Preserve complete NDJSON tool turns, thinking, usage and embeddings metadata through the pinned SDK. Map standard generation and structured output options to the native request.
- Require Kujo 1.6.0 or later. Preserve the published release install path.

## 0.1.11

- Standardized README headings with the native provider inventory.

## 0.1.10 - 2026-08-27

- Standardize README badges and move implementation evidence into `docs/`.

## 0.1.9 - 2026-08-27

- Update release metadata and the clean-room install smoke to 0.1.9.
- Keep the installed-consumer smoke explicit about the installed package module roots.
- Clarify that the operated public registry is not available yet and document the immutable GitHub-tag install path.
- Improve the 30-second quick-start example formatting.

## 0.1.3

- Make the installed-package smoke ref configurable while defaulting to this release.

## 0.1.2

- Add a reproducible clean-room Kennel installation and installed-consumer smoke gate.

## 0.1.1

- Pin the AI SDK dependency to the immutable v1.1.0 release.

## 0.1.0

- Initial native Ollama client and Kujo AI SDK provider-driver package.
## 0.1.8 - 2026-08-26

- Publish final implementation and phase-2 release evidence.

- Export the native and provider APIs from the package-root compatibility shims.

- Fix the installed consumer smoke to use the AI SDK's canonical `src.ai_sdk` public module path.
- Keep the reusable Kennel install gate pinned to this immutable package release.
