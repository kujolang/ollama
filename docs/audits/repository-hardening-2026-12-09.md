# Ollama transport result verification

Reviewed `main` at `f1b53e63f39713447867c417fd32ebd3c04d1888` and fixed the native request boundary in `a6d59f367b2900fca546dadbe46fc21e38bba0e2`. A transport that returned a plain dictionary bypassed both Result arms and left native chat and streaming without a usable failure response. Native requests now check the transport return type and return an error through the existing shapes. Local and Cloud authentication rules and response schemas were preserved.

The new deterministic fixture failed against the baseline and passed after the fix. The offline release gate passed 19 tests on Kujo 1.10.0 with the SDK source at the manifest pin. A fresh Kennel workspace installed the verified local commit, reinstalled it, validated the manifest and ran the installed consumer smoke. Both patched files were compared byte for byte with the installed copy. `git diff --check` passed. Live Ollama and the public release tag were outside this verification.

## JSON diagnostic follow-up

Reviewed `main` at `34fd7f23b3905900800dded9d6018b2cbea9153a`. Commit `263b5cb6d07c08cb61f15c255447410583b46e6a` preserves unquoted literals in valid JSON diagnostics when no decoded string contains the credential. Plain-text and structured credential redaction remain in place. The new error response fixture first failed with a JSON parse error.

The source review covered native chat and NDJSON, explicit model lifecycle operations, localhost and cloud credential modes, and the descriptor-only SDK driver. The runtime enforces finite request and response limits. The package depends on the exact pinned AI SDK commit and defines no hosted worker, local prompt builder or persistent state. The provider descriptor and native adapters retain their existing response shapes. No performance change is claimed.

The full offline gate passed 20 tests on Kujo 1.6.0 and 1.10.0. A fresh Kennel install validated the manifest, matched the committed native source byte for byte, and passed the installed consumer smoke. `git diff --check` passed. No live service or published tag was touched.
