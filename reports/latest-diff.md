# SF Express HK Location Sync Report

> **Last Updated**: `2026-12-01 22:54 (HKT UTC+8)`

---

## Summary

| Metric | Count |
| :--- | :--- |
| **Previous total** | 1629 |
| **Current total** | 1626 |
| **Stores** | 139 |
| **Lockers** | 1036 |
| **Partners** | 451 |
| **Added** | 0 |
| **Removed** | 3 |
| **Updated** | 1 |
| **Unchanged** | 1625 |

---

## Count Deltas

| Category | Previous | Current | Delta | Delta % | Baseline Source | Gate Result |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| total | 1629 | 1626 | -3 | -0.18% | previous_locations_feed | ✅ PASS |
| stores | 139 | 139 | +0 | +0% | previous_locations_feed | ✅ PASS |
| lockers | 1039 | 1036 | -3 | -0.29% | previous_locations_feed | ✅ PASS |
| partners | 451 | 451 | +0 | +0% | previous_locations_feed | ✅ PASS |
| tcCodes | 1625 | 1622 | -3 | -0.18% | previous_metadata.coverage.tc_record_count | ✅ PASS |
| enCodes | 1623 | 1620 | -3 | -0.18% | previous_metadata.coverage.en_record_count | ✅ PASS |

---

## Source Coverage & Status

| Metric | Value |
| :--- | :--- |
| TC API areas | 112/112 succeeded |
| EN API areas | 112/112 succeeded |
| TC unique codes | 1622 |
| EN unique codes | 1620 |
| Partner PDF HTTP Success | 8/8 |
| Partner PDF Parser Completed | 8/8 |
| Partner PDF Semantic Success | 5/8 |
| Partner PDF Quality Failures | 3 |
| Valid Partner PDF Records | 418 |
| Quarantined PDF Records | 11 |
| PDF Quarantine Ratio | 2.6% |
| SSR records | 190 |
| Bilingual match rate | 99.9% |
| District resolved | 1626 |
| District unresolved | 0 |
| With English data | 1620 |
| Missing English | 6 |

---

## Pipeline Execution Status

| Metric | Count |
| :--- | :--- |
| **Pipeline Blocking Errors** | 0 |
| **Pipeline Execution Warnings** | 5 |
| **Record Quality Warnings** | 245 |
| **Record Quality Info Flags** | 60 |
| **Record Quality Errors** | 0 |

---

## Record Quality Flags Summary

| Flag Type | Count |
| :--- | :--- |
| SOURCE_TC_EN_STREET_NUMBER_CONFLICT | 93 |
| ENGLISH_FIELD_CONTAINS_CJK | 87 |
| ADMIN_DISTRICT_ALIAS_APPLIED | 42 |
| SOURCE_TC_EN_UNIT_CONFLICT | 38 |
| SOURCE_TC_EN_BUSINESS_HOURS_CONFLICT | 19 |
| DUPLICATE_ADDRESS_SUFFIX | 10 |
| MISSING_ENGLISH_RECORD | 6 |
| SOURCE_FORMATTING_ARTIFACT | 4 |
| MISSING_COORDINATES | 4 |
| SUBDISTRICT_ADDRESS_CONFLICT | 2 |

---

## Pipeline Execution Warnings (5)

- ⚠️ Partner PDF overall quarantine ratio 2.6% exceeds warning threshold 1% (11/429 quarantined)
- ⚠️ Partner PDF 'OK_KLN_TC' quarantine ratio 6.7% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_HK_TC' quarantine ratio 4.5% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_NT_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Quarantined 4 corrupted or ambiguous partner PDF records (reasons: SERVICE_CODE_MISMATCH)

---

## Added Locations (0)

*(No added locations)*

---

## Removed Locations (3)

- `H852FB03P` [順豐智能櫃] 自助櫃 大埔科學園一期2E座 -- 大埔科學園一期2E座地下*
- `H852FB06P` [順豐智能櫃] 自助櫃 大埔科學園二期18E座 -- 大埔科學園二期18E座地下*
- `H852FB15P` [順豐智能櫃] 自助櫃 大埔科學園三期19W座(二號櫃) -- 大埔科學園三期19W座地下(二號櫃)*

---

## Updated Locations (1)

- `852PC3003` 合作店 rainbow pet shop
  - business_hours: `"12:00-20:30 周六:12:00-20:00 周日:12:00-20:00 節假日:12:00-20:00"` -> `"12:00-20:00 周六:12:00-20:00 周日:12:00-20:00 節假日:12:00-20:00"`
  - business_hours_en: `"12:00-20:30"` -> `"12:00-20:00"`
