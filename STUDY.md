# e422m-experiment-coordination-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One memory turns four agents into one experiment scheduler.

| | |
|---|---|
| OMEGA seal | OMEGA-000000583 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:21:25Z |
| Merkle root | `688a63910b203efeba82da142130e35e446eb4434ecbbeadf647a9dee4f626b2` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **GOVERNED_MEMORY_EXPERIMENT_COORDINATION_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e422m-experiment-coordination-2026-11-27/`.

## Contents

- `E422M_ACCEPTANCE_REGISTRY.json`
- `E422M_DEVIATIONS.json`
- `E422M_EXTERNAL_REVIEW_STATUS.json`
- `E422M_FINAL_REPORT.md`
- `E422M_LIMITATIONS.md`
- `E422M_MANIFEST.json`
- `E422M_MEMORY.jsonl`
- `E422M_MEMORY_PUBKEYS.json`
- `E422M_NEXT_PLAN.md`
- `E422M_OMEGA_SEAL.json`
- `E422M_PREREGISTRATION.json`
- `E422M_PREREGISTRATION_FREEZE.json`
- `E422M_PUBKEY.pem`
- `E422M_PUBLIC_SUMMARY.md`
- `E422M_RUN_REPORT.json`
- `E422M_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e422m_offline.py`
