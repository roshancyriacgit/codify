# Codify — Deterministic Software Evolution Engine

Codify is a deterministic compiler-style system for evolving software repositories.

It treats software change as a reproducible pipeline:

manifest
→ immutable blobs (R2)
→ symbol index
→ rule evaluation
→ findings
→ patch generation
→ provenance ledger

Given identical inputs, Codify always produces identical outputs.

This repository is a complete technical reference.

Start here:
• SPEC.md — formal system definition
• docs/how-it-works.md — execution mechanics
• docs/state-machine.md — lifecycle
• docs/replay.md — reproducibility
• schema/schema.sql — storage model
• fixtures/ — deterministic example
