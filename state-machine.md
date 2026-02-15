# Run State Machine

CREATED
→ INGESTING
→ SYMBOL_PASS
→ RULE_PASS
→ PATCH_PASS
→ COMPLETED

Any error transitions directly to FAILED.

No rollback stage exists because commits occur only after success.
