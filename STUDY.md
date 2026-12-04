# ksr2-keystone-supreme-rsi-evolution-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001576 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T17:15:01Z |
| Merkle root | `77b2f73bc892c1485e1d4389a27820e18540010bc8e249ff8fb72575833e1cd2` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr2-keystone-supreme-rsi-evolution-2026-12-01/`.

## Contents

- `GOVERNED_LEDGER.json`
- `KSR_2_REPORT.json`
- `KSR_2_ROWS.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `SALTS_REVEALED.json`
- `SOURCE_PROVENANCE.json`
- `TAMPER_RESULTS.json`
- `verify_ksr_2_offline.py`
