# Universal AI Development Assistant

> **Status:** alpha research/development project. The repository is not presented as a production-ready, security-audited, or performance-certified platform.

Universal AI Development Assistant is an experimental multi-provider developer-assistant platform. The codebase explores provider abstraction, routing, code-oriented API actions, usage tracking, and a local web interface around multiple AI backends.

## Scope

The repository is intended for:

- experimenting with a common interface across multiple AI providers;
- testing provider selection, fallback, and cost-aware routing ideas;
- exposing code-oriented operations through a backend API;
- integrating a frontend and editor-facing workflow around those APIs;
- measuring behavior before making production reliability or performance claims.

Provider APIs, model names, prices, rate limits, and SDK behavior change over time. Treat the tracked provider configuration as implementation state, not as a current catalog of every model offered by each vendor.

## Architecture

```text
Frontend / editor client
        |
        v
Rust backend API
        |
        +-- provider abstraction
        +-- routing / fallback
        +-- usage and cost tracking
        +-- caching / rate limiting
        +-- health and metrics surfaces
        |
        v
Configured AI providers
```

The repository contains backend, frontend, configuration, and integration surfaces for providers such as OpenAI-compatible endpoints, Anthropic, Google, Groq, OpenRouter, Together, Cohere, and local Ollama-style deployments where configured.

## Quick start

### 1. Clone

```bash
git clone https://github.com/salihcankurnaz/universal-ai-dev-assistant.git
cd universal-ai-dev-assistant
```

### 2. Configure environment

```bash
cp .env.example .env
```

Add only the credentials for providers you intend to use. Do not commit `.env` files or API keys.

### 3. Run with Docker

```bash
docker-compose up -d
```

### 4. Or run components locally

Backend:

```bash
cd backend
cargo run
```

Frontend:

```bash
cd frontend
npm install
npm start
```

## API examples

Health check:

```bash
curl http://localhost:8080/health
```

Code completion request:

```bash
curl -X POST http://localhost:8080/api/v1/complete \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "def fibonacci(n):",
    "language": "python",
    "max_tokens": 100
  }'
```

Code-analysis request:

```bash
curl -X POST http://localhost:8080/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "code": "function add(a, b) { return a + b; }",
    "language": "javascript",
    "analysis_type": "quality"
  }'
```

Provider and metrics surfaces, when enabled by the current backend implementation:

```bash
curl http://localhost:8080/api/v1/providers
curl http://localhost:8080/api/v1/models
curl http://localhost:8080/api/v1/metrics
```

## Configuration

Typical environment variables include provider keys and local endpoint configuration, for example:

```bash
OPENROUTER_API_KEY=...
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
GOOGLE_API_KEY=...
GROQ_API_KEY=...
OLLAMA_BASE_URL=http://localhost:11434
```

Exact required variables depend on the providers enabled in the checked-out revision.

## Testing

Backend:

```bash
cd backend
cargo test
```

Frontend, where the tracked package scripts support it:

```bash
cd frontend
npm test
```

Before treating a deployment as reliable, also test the exact provider configuration, credentials, network conditions, concurrency, failure modes, and model versions used in that deployment.

## Security and reliability boundary

The repository includes implementation surfaces for authentication, rate limiting, input handling, caching, health checks, and logging. Their presence is **not** evidence of a completed security audit or production hardening.

In particular:

- never commit provider secrets;
- isolate test credentials from production accounts;
- validate provider-specific request and response handling;
- review logging paths for accidental secret or source-code exposure;
- load-test the exact deployment before making latency or scalability claims;
- do not infer compliance certification from the presence of security-oriented components.

## Performance boundary

No universal latency, throughput, cost-saving, availability, or scalability guarantee is claimed. Performance depends on provider response time, selected models, network conditions, cache state, rate limits, request size, and deployment topology.

Any published benchmark should record at least:

- commit SHA;
- provider/model identifiers;
- request workload;
- hardware and network context;
- concurrency;
- cache state;
- raw latency/error observations;
- measurement date.

## Project status

This repository should be read as an **integration and systems prototype**. Useful next hardening steps include:

1. provider-contract tests against current APIs;
2. reproducible end-to-end integration tests;
3. explicit supported/unsupported feature matrix;
4. benchmark fixtures with raw result artifacts;
5. dependency and secret-scanning CI;
6. threat modeling and independent security review before production use.

## Contributing

Issues and pull requests are welcome when they include a reproducible problem statement or a clearly scoped change. Avoid adding new provider or performance claims without a test or source that can be independently checked.

## License

See the repository's [`LICENSE`](LICENSE) file for the current project license.
