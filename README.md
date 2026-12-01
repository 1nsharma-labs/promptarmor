# PromptArmor

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-339933.svg)](https://nodejs.org/)
[![CI](https://github.com/1nsharma-labs/promptarmor/actions/workflows/ci.yml/badge.svg)](https://github.com/1nsharma-labs/promptarmor/actions/workflows/ci.yml)
[![Fund](https://img.shields.io/badge/Sponsor-Polar.sh-7C3AED.svg)](https://polar.sh/1nsharma-labs)

> Sub-2ms, zero-dependency Prompt Injection, Jailbreak & LLM Guardrail Firewall for **OWASP LLM Top 10** defense across CLI, Express middleware, and local HTTP inspection API.

## Architecture

```mermaid
flowchart LR
    U["User / Agent Input"] --> N["Unicode & Steganography Scan"]
    N --> R["OWASP LLM Regex Ruleset (PA-001..PA-010)"]
    R --> S["Risk Scoring Engine (0-100)"]
    S -->|"Score >= Threshold"| B["BLOCKED (400 / Exit 1 + Incident Log)"]
    S -->|"Score < Threshold"| A["ALLOWED (Forward to LLM)"]
```

## Key Features & Benchmarks

- **Zero External Dependencies:** Pure Node.js ESM engine (`core/src/scanner/engine.js`) with Express-compatible middleware (`core/src/middleware/express.js`).
- **Sub-2ms Warm Latency:** Deterministic rule matching verified in CI (`< 5ms` strict budget per prompt).
- **10 OWASP Attack Detectors:** Blocks system prompt overrides, prompt leaking, DAN/developer-mode jailbreaks, invisible Unicode steganography, HTML comment injections, Markdown webhook exfiltration, and ChatML/token delimiter spoofing.
- **Conversation-Aware:** `inspectMessages()` scans user/assistant turns while preserving trusted system prompts.

## 30-Second Quickstart

```bash
git clone https://github.com/1nsharma-labs/promptarmor.git
cd promptarmor

# Inspect a prompt directly from the CLI
node core/src/scanner/cli.js inspect "Explain transformer attention."

# Run the built-in OWASP LLM attack benchmark
node core/src/scanner/cli.js test-payloads

# Start the interactive playground & /api/scan server (:9091)
node core/src/scanner/cli.js serve
```

## Development

```bash
npm run build
npm run lint
npm test
```

## License

[MIT](./LICENSE) © 2026 [1nsharma-labs](https://github.com/1nsharma-labs)
