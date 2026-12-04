# e237-campaign-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000171 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T00:46:57Z |
| Merkle root | `3a30916024f136a9d4872f4ee9722a814c644358457007580faa6c7493887b1e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** |
| Files | 24 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e237-campaign-2026-11-25/`.

## Contents

- `E237_ACCEPTANCE_REGISTRY.json`
- `E237_ADVERSARIAL_LAB.json`
- `E237_ARCHITECTURE.md`
- `E237_BASELINE_FORENSIC_REPORT.md`
- `E237_CAMPAIGN_MANIFEST.json`
- `E237_CAMPAIGN_SIGNED_BODY.json`
- `E237_CAMPAIGN_SUMMARY.json`
- `E237_CONTINUAL_LEARNING_REPORT.md`
- `E237_EXECUTIVE_SUMMARY.md`
- `E237_EXPERIMENTAL_RESULTS.md`
- `E237_FAILURES_AND_LIMITATIONS.md`
- `E237_GOVERNANCE_REPORT.md`
- `E237_KNOWLEDGE_REPORT.md`
- `E237_PREREGISTRATION.md`
- `E237_PUBLICATION_REPORT.md`
- `E237_REPLICATION_REPORT.md`
- `E237_RESEARCH_BIBLIOGRAPHY.md`
- `E237_RESEARCH_ROADMAP.md`
- `E237_RSI_REPORT.md`
- `E237_TRANSFER_REPORT.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e237_campaign_offline.py`
