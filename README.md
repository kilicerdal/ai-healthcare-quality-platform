# AI Healthcare Quality Automation Platform

![Node 24](https://img.shields.io/badge/Node-24-339933?logo=nodedotjs) ![Tests: Playwright](https://img.shields.io/badge/Tests-Playwright-2EAD33) [![MIT license](https://img.shields.io/github/license/kilicerdal/ai-healthcare-quality-platform)](LICENSE)
[![Healthcare Quality Automation](https://github.com/kilicerdal/ai-healthcare-quality-platform/actions/workflows/playwright.yml/badge.svg)](https://github.com/kilicerdal/ai-healthcare-quality-platform/actions/workflows/playwright.yml)

A healthcare claims integration lab testing API contracts, PostgreSQL persistence and simulated S3/SQS processing. Inspect acknowledgement failure, redelivery and conflicting payloads.

**Review in five minutes:** [Reviewer journey](docs/REVIEWER_GUIDE.md) · [Setup and test commands](docs/REVIEWER_GUIDE.md#choose-a-path) · [Evidence and limitations](docs/EVIDENCE.md) · [Current main CI](https://github.com/kilicerdal/ai-healthcare-quality-platform/actions?query=branch%3Amain)

> Synthetic data and locally simulated services; default assertions are deterministic, with no real AWS deployment or clinical decisions.

[![Conceptual overview of ai-healthcare-quality-platform; not an execution screenshot](docs/assets/social-preview.png)](docs/REVIEWER_GUIDE.md)


**Start here:** [75-second walkthrough](docs/media/walkthrough.webm?raw=true) · [Sample report](docs/samples/ai-validation-report.zip?raw=true) · [Engineering decisions](docs/ENGINEERING.md) · [Run locally](#one-command-demo-environment)

The main failure case is a queue acknowledgement that fails after a claim is committed. Redelivery must return the original claim, while changed content at the same key must conflict. The project uses synthetic data, PostgreSQL, and locally simulated AWS services.

**How this differs from [Healthcare Quality Lab](https://github.com/kilicerdal/healthcare-quality-lab):** this platform focuses on API contracts, PostgreSQL persistence, and simulated S3/SQS message processing. The lab focuses on business-rule correctness, independent checking of AI expectations, review gates, and payment concurrency/recovery.

## See the results

![Recorded local deterministic AI validation report, November 3, 2026](docs/images/ai-validation-report.jpg)

*Historical selected eight-test report; predates later retry/input-boundary controls. Capture commit was not recorded. [Evidence inventory and current CI](docs/EVIDENCE.md).*

[75-second captioned walkthrough](docs/media/walkthrough.webm?raw=true) · [Download sample HTML report ZIP](docs/samples/ai-validation-report.zip?raw=true)

The screenshot and report show eight deterministic AI validation tests run locally on November 3, 2026. This is a selected subset, not the full regression suite or a live Ollama demonstration. Extract the ZIP and open `index.html` to inspect the checks. The walkthrough uses actual report screenshots, with captions and no narration.

The complete Docker setup and regression suite also passed in [CI run 41663498497](https://github.com/kilicerdal/ai-healthcare-quality-platform/actions/runs/41663498497).

## Review the code

| Example                                                             | What it demonstrates                                       |
| ------------------------------------------------------------------- | ---------------------------------------------------------- |
| [Claims API](app/server.js)                                         | Input validation, parameterized SQL, and response handling |
| [API validation tests](tests/api/claimsValidation.spec.js)          | Invalid inputs and boundary conditions                     |
| [Contract tests](tests/contract/claimsContract.spec.js)             | Response schema validation                                 |
| [Database tests](tests/database/claimsDatabase.spec.js)             | Persisted claim verification                               |
| [SQS ingestion tests](tests/e2e/sqsClaimsIngestion.spec.js)         | Event-driven integration using simulated AWS services      |
| [AI scenario validator tests](tests/ai/aiScenarioValidator.spec.js) | Validation of AI-generated scenarios                       |
| [CI workflow](.github/workflows/playwright.yml)                     | PostgreSQL/Moto setup, execution, and reports              |

## Technology Stack

| Technology             | Purpose                          |
| ---------------------- | -------------------------------- |
| Playwright             | API and end-to-end automation    |
| JavaScript / Node.js   | Automation framework and backend |
| Express                | Healthcare claims REST API       |
| PostgreSQL             | Database validation              |
| AWS SDK                | S3 and SQS integration           |
| Moto                   | Local AWS service simulation     |
| Ollama / Qwen2.5-Coder | AI-assisted testing              |
| GitHub Actions         | CI/CD automation                 |

## Architecture

```mermaid
flowchart LR
  Tests[Playwright API contract and database tests] --> API[Claims REST API]
  API --> DB[(PostgreSQL)]
  Tests --> Storage[Moto simulated S3]
  Tests --> Queue[Moto simulated SQS]
  Queue --> Processor[Claim processor]
  Storage --> Processor
  Processor --> API
  Processor --> Ack[Acknowledge only after successful processing]
  Ack --> Queue
  Rules[Authored AI scenarios] --> Validators[Deterministic rule validators]
  Optional[Optional local Ollama] --> Validators
```

The queue may redeliver after an API commit if acknowledgement fails. A stable object-derived identity and database uniqueness protect the retained claim from duplicate ingestion; this is not exactly-once infrastructure delivery. Moto stays local and uses synthetic credentials. Optional live model tests are separate from deterministic validation.

## Automated Test Suites

| Suite                                  | Command                   |
| -------------------------------------- | ------------------------- |
| Smoke                                  | `npm run test:smoke`      |
| Sanity                                 | `npm run test:sanity`     |
| Regression (excludes tests tagged @ai) | `npm run test:regression` |
| AI directory                           | `npm run test:ai`         |
| Contract                               | `npm run test:contract`   |

Suite selections can overlap. For current discovered tests, run `npx playwright test --list`; for executed totals and outcomes, inspect the corresponding CI run. Static test totals are omitted because the suite is evolving.

## Test Coverage

- JSON Schema contract validation using AJV
- Healthcare API health checks
- Claim creation and retrieval
- Missing required field validation
- Negative and zero claim amount validation
- Invalid claim amount validation
- Invalid service date validation
- Boundary value testing
- PostgreSQL data persistence
- S3 upload and retrieval
- S3-to-PostgreSQL processing
- SQS event-driven processing
- Risk-based test selection
- AI-assisted test generation
- AI-assisted failure analysis
- AI risk explanation

## AI-Assisted Testing

The framework integrates a locally hosted Ollama model.

AI supports test generation, failure analysis, and risk explanations. Deterministic code controls test selection and test assertions.

AI-generated recommendations do not automatically become application requirements.

## CI/CD Pipeline

The [Healthcare Quality Automation workflow](.github/workflows/playwright.yml) runs on pushes to `main` and `fix/**`, pull requests to `main`, and manual dispatch.

It provisions PostgreSQL and Moto, creates the claims table and simulated S3/SQS resources, starts the API, runs regression tests, and runs selected deterministic AI validation tests. The current workflow retains job summaries and logs for investigation. Generate HTML reports locally; older workflow runs may contain uploaded artifacts.

Tests that call a live local Ollama model require that service separately. The deterministic AI validation subset in CI does not imply that every model-dependent test runs there.

## One-command demo environment

**Recommended reviewer path.** Manual [local setup](#local-setup) is for implementation work; [live Ollama tests](#ai-assisted-testing) require a separate optional model.

Requires a running Docker engine with Compose v2, Node.js 24, npm, and available local ports 3000, 5000, and 5432. Check `docker info` before starting; installing the Docker CLI alone does not start an engine.

```bash
npm ci
npm run demo:up
npm run demo:test
npx playwright show-report
```

`demo:up` builds the API, starts PostgreSQL and Moto, and initializes the claims table, S3 bucket, and SQS queue. The command waits for service health checks. `demo:test` runs serially against these local services. Ollama-dependent tests are a separate workflow.

```bash
npm run demo:down
```

On macOS, AirPlay Receiver may already own port 5000. Keep that service running and choose another loopback port for Moto:

```bash
MOTO_PORT=55000 npm run demo:up
LOCAL_AWS_ENDPOINT=http://127.0.0.1:55000 npm run demo:test
MOTO_PORT=55000 npm run demo:down
```

`MOTO_PORT` changes only the host mapping; containers still reach Moto on port 5000. Keep `LOCAL_AWS_ENDPOINT` aligned when running tests on the host. Ports 3000 and 5432 must still be available. For isolated parallel checkouts, pass a unique `COMPOSE_PROJECT_NAME` to all three commands so containers and volumes are not shared.

Stopping preserves the PostgreSQL volume. The API image runs its idempotent schema migration before serving, so setup does not require a host SQL bind mount (which can fail when a VM-based Docker engine cannot share the checkout directory). The credentials are local demo values and ports bind to loopback. This environment uses synthetic data and is intended for local development. Use the alternate Moto port above when needed; ports 3000 and 5432 must be free. Container startup is validated by the [Demo environment workflow](.github/workflows/demo-environment.yml).

## Local Setup

**Developer path.** For a quick review use the Docker demo above. Ollama is optional and only needed for model-dependent tests.

Prerequisites:

- Node.js 24 (matching CI)
- PostgreSQL
- Docker-compatible container runtime
- Moto for simulated AWS services
- Ollama for AI tests

Clone the project and install dependencies:

```bash
git clone https://github.com/kilicerdal/ai-healthcare-quality-platform.git
cd ai-healthcare-quality-platform
npm ci
```

Before running the full regression suite, initialize PostgreSQL, the claims table, Moto, the `healthcare-claims-local` bucket, and the `healthcare-claims-queue` queue. The [CI workflow](.github/workflows/playwright.yml) contains the reference schema and initialization commands. Database connections use `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD`; configure these for your local environment.

Start the healthcare API in a separate terminal after initializing the database:

```bash
npm run db:migrate
node app/server.js
```

Run regression tests:

```bash
npm run test:regression
```

Run AI tests:

```bash
npm run test:ai
```

## Reliability checks

```bash
npm run test:unit
```

These deterministic tests cover malformed queue messages, batch continuation, storage/API failures, acknowledgement failures, and invalid AI scenarios without Docker or a live model. CI runs them before integration tests.

Queue processing acknowledges only successfully processed messages. It continues with later messages when an earlier one fails, then throws an `AggregateError` containing the causes and the successfully acknowledged `processedClaims`. Failed messages remain available for queue retry. Delivery remains at-least-once; the API uses a database unique index and atomic upsert to avoid duplicate claims for a repeated idempotency key. Queue ingestion now uses an idempotency key derived from the S3 bucket and object key. Identical retries return the original claim; a changed payload at the same key returns HTTP 409. A deployed dead-letter queue remains future work.

The SQS ingestion test creates a unique temporary queue. S3 ingestion and database verification tests use unique synthetic member IDs and clean up their records and objects in `finally` blocks. Other API tests still use a disposable test database; cleanup is not yet universal.

For an interview walkthrough, see [engineering decisions and failure cases](docs/ENGINEERING.md).

## Security

- Synthetic healthcare data only
- No real patient information
- AWS services simulated locally using Moto
- No production AWS credentials required
- No real AWS cloud deployment

## Project Goals

Demonstrate Senior SDET capabilities in:

- Automation framework architecture
- API and database testing
- Cloud integration testing
- CI/CD implementation
- AI-assisted quality engineering
- Risk-based testing
- Test reporting and failure analysis

## Retry contract

`POST /api/claims` accepts an optional `Idempotency-Key` header (up to 128 characters). The same key and normalized claim fields return the original claim with HTTP 201, including concurrent requests. Reusing the key with different claim fields returns HTTP 409. Requests without the header retain ordinary create behavior. Startup applies additive schema migrations, including existing Docker volumes.

Queue ingestion derives the key from the bucket and object key. Use immutable, unique object keys for distinct claims. Deduplication lasts while the claim row is retained; this is not an exactly-once delivery guarantee.

## CI report access

Open the GitHub Actions run summary for pass, fail, flaky, and skipped execution counts. If an earlier step prevents a suite from running, the summary marks its report as not generated. Current CI retains summaries and logs without uploading report artifacts. To inspect HTML test steps and failure evidence, run the local demo and open its report with `npx playwright show-report`. Artifacts on older runs describe those historical executions. These execution counts are not code coverage percentages.

## API response contracts

The [OpenAPI 3.1 specification](openapi/healthcare-api.json) documents JSON response schemas, the optional retry header, and HTTP 409 conflicts. Contract tests validate success, health, validation-error, missing-resource, replay, and conflict responses against those schemas. Date and timestamp checks use full AJV format validation. Unit checks also reject malformed IDs, leaked persistence fields, and undocumented statuses. The shared claim schema is checked against the OpenAPI component to prevent drift.

## Input boundaries

Claim identifiers must be nonblank text within the existing database column limits (50 characters for member/provider IDs, 20 for diagnosis codes). Amounts must be positive, fit `NUMERIC(12,2)`, and have at most two decimal places. Sub-cent and overflowing inputs return HTTP 400 before persistence. Malformed JSON and oversized bodies use the documented JSON error shape. Integration checks verify rejected requests leave no claim records behind.

## Recorded redelivery case study

The companion eAI story uses actual synthetic-data capture from the local API, PostgreSQL and Moto. A deliberately failed queue acknowledgement follows a committed claim. Redelivery must return the original claim, while changed content at the same object key must conflict. Amounts are synthetic input values, not payments.

The clients support alternate loopback ports through `LOCAL_AWS_ENDPOINT` and `CLAIMS_API_URL`, and reject non-loopback destinations. Explicit synthetic credentials avoid AWS credential discovery. `DB_SCHEMA` is limited to generated `health_test_*` schemas for isolated capture.

Requires Python 3.10 or newer for the pinned Moto simulator (CI uses Python 3.13). On macOS, the system Python may be older; select a supported interpreter explicitly.

```bash
python3.13 -m venv .venv
.venv/bin/pip install -r requirements-simulator.txt
.venv/bin/moto_server -H 127.0.0.1 -p 4311
# In another terminal, with the disposable eai_quality PostgreSQL lab on 55432:
npm ci
npm run showcase:capture
```

The capture command requires a clean committed checkout so the exported source commit is exact. It writes `artifacts/claim-redelivery.json`, uses a fresh schema, queue and object, and cleans them up. No real AWS account, live model or patient data is used.

The existing CI workflow now runs only for public repositories on a standard Ubuntu runner. It retains job summaries and logs rather than uploading report artifacts or creating package caches. The older artifact-download directions above describe previous workflow runs; current reports can be generated locally. This keeps the current workflow within free public-runner execution and avoids added artifact storage. The separate Playwright showcase now has dedicated offline CI; its five archived workflows and paid integrations remain disabled.

## Contributing and maintenance

[Contributing](CONTRIBUTING.md) · [Security reporting](SECURITY.md) · [Dependency maintenance](docs/DEPENDENCY_MAINTENANCE.md).

## License

This project's original code is licensed under the [MIT License](LICENSE), copyright (c) 2026 Erdal Kilic. Third-party dependencies and separately attributed materials retain their own licenses.

## Compatibility and maintenance

[Supported versions, quick/full checks, dependency decisions and upgrade policy](docs/MAINTENANCE.md). Historical evidence stays dated; current CI status is linked above.
