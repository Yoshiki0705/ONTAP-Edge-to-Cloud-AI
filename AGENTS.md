# AGENTS.md

> Edge-to-cloud data collection, analytics, and AI pipelines from Raspberry Pi and SORACOM to AWS services

This file is read on every turn and cannot be made conditional, so it holds only
what applies to every turn. Work-specific material lives in `docs/agent/` and is
indexed below; `scripts/check_agent_context_budget.py` fails if it creeps back.

## Project Overview

Reference architectures connecting IoT/edge devices (Raspberry Pi, SORACOM
cellular gateways) to AWS analytics and AI services (Athena, Glue, SageMaker,
Bedrock, Rekognition), with FSx for ONTAP as the storage layer.

## Build & Test Commands

The Makefile owns the path inventory; CI calls these same targets.

```bash
make dev-install   # pinned tooling into .venv (first run)
make check         # lint + security + test + drift — what CI runs
make help          # every target
```

Do not invoke `ruff`, `bandit`, `cfn-lint` or `pytest` directly: bare commands
resolve to whatever is on PATH, which is not what CI installs.

## Coding Conventions

- Python 3.12 for edge scripts and Lambda functions (the Lambda runtime; note
  `.venv` may be newer — see `make tool-versions`)
- CloudFormation and SAM (YAML) for infrastructure. There is no CDK and no
  TypeScript here; `make lint-cfn` runs cfn-lint over the templates listed in
  `CFN_TEMPLATES`
- Structured JSON logging
- Type hints required for all Python functions

## Always applies

**Naming.** First mention **Amazon FSx for NetApp ONTAP**, then **FSx for
ONTAP**. Never `FSxN`, bare `FSx`, or `FSx ONTAP`. Access points are **S3 Access Points**, written in full; `S3 AP` is not a
short form AWS sanctions. Existing uses are grandfathered. Do not propose NetApp Workload Factory, NetApp Console or BlueXP;
use the native equivalent (CloudWatch, ONTAP REST API, FabricPool, AWS DataSync,
Snapshot/FlexClone/SnapMirror). Verbatim external citation titles are the only
exception, marked `allow:naming` on that line.

**Comparisons.** Present options, not rankings. State trade-offs symmetrically,
including those of the recommended option. Describe other products factually;
let the reader choose against their own constraints.

**Service lifecycle.** A service closed to new customers, in maintenance, or
sunset cannot be a recommendation for new work: a reader following it cannot
build what the document describes. Check status before naming a service, and
when a document mentions one, say so there and give a current alternative.

**Public-output safety.** Never commit personal or persona names, email
addresses, AWS account IDs, internal IPs or hostnames, support case numbers, or
vendor-internal ticket IDs. Use role-based references ("Storage Specialist lens")
and "an internal product request (tracked)". Keep review-process metadata
(round counts, review dates, lens counts) out of published docs.

**Untrusted input.** A device ID, MQTT topic level or S3 key that arrives in an
event is publisher-controlled. Validate it before it reaches a path, a key or a
SQL statement — see `cloud/iot_ingestion/identifiers.py`.

**Bilingual docs.** `docs/ja/` is primary, `docs/en/` mirrors it. Matching
`## ` structure and count; both change in the same commit.

**Japanese headings.** A section heading at `##` or below is a noun phrase, not a
sentence, and nominalising it must not drop the assertion it carries. `make
headings` enforces this; the rule, the exclusions and the
`<!-- allow:heading-style -->` escape are in
[docs/agent/reference-doc-quality.md](docs/agent/reference-doc-quality.md).

## Index — read these when the work calls for it

| Read when | Document |
|---|---|
| Adding or changing a quality gate; a CI failure you do not recognise | [docs/agent/quality-gates.md](docs/agent/quality-gates.md) |
| Editing a GitHub Actions workflow; adding a dependency | [docs/agent/supply-chain-security.md](docs/agent/supply-chain-security.md) |
| Naming an AWS service in a design; correcting an existing mention | [docs/agent/service-lifecycle.md](docs/agent/service-lifecycle.md) |
| Writing or revising a reference doc or guide | [docs/agent/reference-doc-quality.md](docs/agent/reference-doc-quality.md) |
| Judging prose style; reading an ai-style finding; choosing which documents to review by eye | [Hub writing-quality criteria](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/agent/writing-quality.md) |
| Changing an architecture diagram; the `.drawio` files are generated, not edited | [docs/diagrams/README.md](docs/diagrams/README.md) |
| Anything touching network boundaries, device identity or plant equipment | [docs/ja/security-design.md](docs/ja/security-design.md) |
| Working with AgentCore Gateway/Lambda targets or Quick Desktop MCP | [docs/agent/agentcore-pitfalls.md](docs/agent/agentcore-pitfalls.md) |
| Touching SnapLock, Object Lock or Vault Lock; writing "no record" about one | [docs/agent/immutability.md](docs/agent/immutability.md) |
| Running or extending the test suites | [TESTING.md](TESTING.md) |
| Driving a multi-step task autonomously (pattern add, verification run, IaC change) | [docs/agent/autonomous-operation.md](docs/agent/autonomous-operation.md) |
