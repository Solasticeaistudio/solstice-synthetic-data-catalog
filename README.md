# Solstice Synthetic Data Catalog

Public catalog of Solstice synthetic data concepts, sample packs, and dataset
cards.

Solstice builds synthetic enterprise operating environments for AI agents,
RAG systems, analytics tools, workflow automation, product demos, and model
evaluation. The catalog is intentionally public-safe: it shows the shape of the
work without publishing private generators or large commercial packs.

## What Is Public Here

- Dataset family summaries
- Intended users and use cases
- Table-level schema sketches
- Release status
- Links to public sample repositories where available
- Dataset cards for sensitive domains where raw data should remain private

## Public Sample Repositories

- [solstice-dataforge-samples](https://github.com/Solasticeaistudio/solstice-dataforge-samples)
- [synthetic-enterprise-ops-sample](https://github.com/Solasticeaistudio/synthetic-enterprise-ops-sample)

## Catalog Files

| Path | Purpose |
| --- | --- |
| `DATASETS.md` | Human-readable catalog |
| `catalog.json` | Machine-readable catalog |
| `METHODOLOGY.md` | Public generation and validation principles |
| `dataset-cards/` | Public-safe dataset cards |

## Design Principles

- Relational data beats isolated flat tables.
- Synthetic data should preserve plausible operational cause and effect.
- Agent evaluation needs evidence chains, not just rows.
- Public samples should be useful without exposing the private engine.
- Sensitive domains get dataset cards and tiny samples before full raw releases.

## Not Included

- private SIMA generators
- customer-specific packs
- production logs
- real personal data
- internal archives
- exact commercial scoring logic
- large parquet shards
- sensitive cyber-operational data
