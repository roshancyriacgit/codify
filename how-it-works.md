# Execution Mechanics

1. Manifest is ingested.
2. Files are uploaded to R2 and hashed.
3. File records inserted into D1.
4. Worker scans files and extracts symbols.
5. Rules execute over symbols.
6. Findings are materialized.
7. Patches are generated mechanically.
8. Provenance links every artifact.

patch → finding → rule → symbol → file → blob

This creates a complete causal graph.
