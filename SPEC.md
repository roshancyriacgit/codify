# Codify Specification

## System Definition

Codify is a deterministic transformation engine operating over source repositories.

Declared inputs:
- manifest
- file blobs
- rule definitions

Derived outputs:
- symbols
- findings
- patches
- provenance

Codify behaves as a distributed compiler.

---

## Core Entities

Project: logical repository container  
File: immutable source blob  
Run: single deterministic execution  
Symbol: extracted syntactic unit  
Finding: rule result  
Patch: unified diff  
Provenance: causal record  

---

## Determinism

Identical inputs MUST produce identical outputs.

Forbidden:
- randomness
- wall-clock time in identifiers
- hidden mutable state

---

## Identifier Derivation

All identifiers are SHA-256 hashes over canonical serialized inputs.

file_id = hash(path + blob_hash)
symbol_id = hash(file_id + name + start_line)
finding_id = hash(rule_id + symbol_id)
patch_id = hash(finding_id + diff)

---

## Execution Phases

INGEST  
SYMBOL_PASS  
RULE_PASS  
PATCH_PASS  
PROVENANCE_COMMIT  

Each phase is idempotent.

---

## Failure Semantics

Any failure aborts execution.
No partial artifacts are committed.
Run transitions to FAILED.

---

## Storage Model

D1 is the sole system of record:
projects, files, symbols, runs, findings, patches, provenance.

R2 stores immutable source blobs only.

---

## Explicit Non-Goals

LLMs  
semantic intent inference  
natural language programming  
probabilistic generation  
interactive editing  

Codify is mechanical.
