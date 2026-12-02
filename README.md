# Shared Eval and Deploy

One eval gate. One compose/Helm template. The other repos in this portfolio should fail CI
the same way, and go air-gapped the same way.

Each project still owns its cases and its scorer. This repo owns the **assertion runner**
and the **deploy template**. CI here replays the committed summaries from
`contract-compliance-reviewer`, `support-ops-agent`, and `legacy-test-writer`. Floors are
not raised to make a run green.

| | |
|---|---|
| **Who it is for** | Someone adding a fifth project who should not invent a third CI story |
| **Proof** | Three summaries vs their floors pass. Compose is ready for `docker compose up --wait`. An "offline" chart that still allows 443 **fails** the checker. |
| **Run it** | `uv sync --extra dev && uv run pytest && uv run seval compose` |

### What this is, and what it is not

**This repo is** the shared rails. The chart and compose file were lifted from the contract
reviewer. The gate file shape was lifted from the three eval runners.

**This repo is not** a cluster you can log into. Helm lint runs in CI. A production install
on a customer's VPC is not claimed here.

Same portfolio: [contract-compliance-reviewer](https://github.com/sssanjithrajesh/contract-compliance-reviewer) ·
[support-ops-agent](https://github.com/sssanjithrajesh/support-ops-agent) ·
[legacy-test-writer](https://github.com/sssanjithrajesh/legacy-test-writer)

![Gates](docs/img/gates.svg)

## What it is

**Eval.** A promptfoo-style check: path, operator, floor. No API key. Each project still
owns its cases and its scorer; this repo owns the gate. CI in this repo replays the
committed summaries from `contract-compliance-reviewer`, `support-ops-agent`, and
`legacy-test-writer`.

**Deploy.** The compose file `contract-compliance-reviewer` already shipped (`depends_on:
condition: service_healthy`, so `docker compose up --wait` actually waits). The Helm chart
it already shipped (non-root, readiness probe, NetworkPolicy that drops 443 when
`offline: true`). Both live here as the template. A checker fails the PR if someone
checks in a compose file that `up --wait` cannot wait on, or an "offline" chart that still
allows HTTPS.

```mermaid
flowchart LR
    R[Project results JSON] --> G[seval gate]
    G -->|below floor| X[CI red]
    G -->|at or above| C[compose checker]
    C --> H[helm lint + air-gap render]
```

| Check | Result |
|---|---|
| Three portfolio summaries vs their floors | pass |
| Compose template ready for `--wait` | pass |
| Offline chart still allows 443 | would fail; the template does not |

## Run it

```
uv sync --extra dev
uv run pytest
uv run seval compose
uv run seval gate --summary examples/summaries/legacy-test-writer.json --gate examples/gates/legacy-test-writer.yaml
```

`uv run seval chart` needs `helm` on PATH. CI installs it.

To put a new project on the same rails: emit a results JSON, write a gate YAML of path
checks, copy `deploy/compose/compose.yaml` next to the Dockerfile, and `helm install` with
`-f` values that set `offline: true` when the customer has no egress.

## What was extracted, not invented

The chart and compose file come from the anchor project. The gate file shape comes from
the three eval runners. This repo is the proof that the pattern is one pattern. Details in
[ATTRIBUTION.md](ATTRIBUTION.md) and [docs/writeup.md](docs/writeup.md).

## Portfolio

[contract-compliance-reviewer](https://github.com/sssanjithrajesh/contract-compliance-reviewer) ·
[support-ops-agent](https://github.com/sssanjithrajesh/support-ops-agent) ·
[enterprise-mcp-hub](https://github.com/sssanjithrajesh/enterprise-mcp-hub) ·
[legacy-test-writer](https://github.com/sssanjithrajesh/legacy-test-writer)
