# Replay Algorithm

Inputs:
manifest, blobs, rules

Procedure:

1. Clear derived tables for target run.
2. Execute pipeline.
3. Recompute identifiers.
4. Compare against stored values.

Any divergence indicates nondeterminism.
