# SF Express HK Location Sync Report

> **Last Updated**: `2026-12-29 14:20 (HKT UTC+8)`

---

## Summary

| Metric | Count |
| :--- | :--- |
| **Previous total** | 1622 |
| **Current total** | 1617 |
| **Stores** | 139 |
| **Lockers** | 1032 |
| **Partners** | 446 |
| **Added** | 0 |
| **Removed** | 5 |
| **Updated** | 0 |
| **Unchanged** | 1617 |

---

## Count Deltas

| Category | Previous | Current | Delta | Delta % | Baseline Source | Gate Result |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| total | 1622 | 1617 | -5 | -0.31% | previous_locations_feed | ✅ PASS |
| stores | 139 | 139 | +0 | +0% | previous_locations_feed | ✅ PASS |
| lockers | 1036 | 1032 | -4 | -0.39% | previous_locations_feed | ✅ PASS |
| partners | 447 | 446 | -1 | -0.22% | previous_locations_feed | ✅ PASS |
| tcCodes | 1618 | 1613 | -5 | -0.31% | previous_metadata.coverage.tc_record_count | ✅ PASS |
| enCodes | 1617 | 1612 | -5 | -0.31% | previous_metadata.coverage.en_record_count | ✅ PASS |

---

## Source Coverage & Status

| Metric | Value |
| :--- | :--- |
| TC API areas | 112/112 succeeded |
| EN API areas | 112/112 succeeded |
| TC unique codes | 1613 |
| EN unique codes | 1612 |
| Partner PDF HTTP Success | 8/8 |
| Partner PDF Parser Completed | 8/8 |
| Partner PDF Semantic Success | 5/8 |
| Partner PDF Quality Failures | 3 |
| Valid Partner PDF Records | 413 |
| Quarantined PDF Records | 11 |
| PDF Quarantine Ratio | 2.6% |
| SSR records | 190 |
| Bilingual match rate | 99.9% |
| District resolved | 1617 |
| District unresolved | 0 |
| With English data | 1612 |
| Missing English | 5 |

---

## Pipeline Execution Status

| Metric | Count |
| :--- | :--- |
| **Pipeline Blocking Errors** | 0 |
| **Pipeline Execution Warnings** | 5 |
| **Record Quality Warnings** | 242 |
| **Record Quality Info Flags** | 60 |
| **Record Quality Errors** | 0 |

---

## Record Quality Flags Summary

| Flag Type | Count |
| :--- | :--- |
| SOURCE_TC_EN_STREET_NUMBER_CONFLICT | 92 |
| ENGLISH_FIELD_CONTAINS_CJK | 85 |
| ADMIN_DISTRICT_ALIAS_APPLIED | 42 |
| SOURCE_TC_EN_UNIT_CONFLICT | 38 |
| SOURCE_TC_EN_BUSINESS_HOURS_CONFLICT | 19 |
| DUPLICATE_ADDRESS_SUFFIX | 10 |
| MISSING_ENGLISH_RECORD | 5 |
| SOURCE_FORMATTING_ARTIFACT | 4 |
| MISSING_COORDINATES | 4 |
| SUBDISTRICT_ADDRESS_CONFLICT | 3 |

---

## Pipeline Execution Warnings (5)

- ⚠️ Partner PDF overall quarantine ratio 2.6% exceeds warning threshold 1% (11/424 quarantined)
- ⚠️ Partner PDF 'OK_KLN_TC' quarantine ratio 6.7% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_HK_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_NT_TC' quarantine ratio 4.9% exceeds warning threshold 1%
- ⚠️ Quarantined 4 corrupted or ambiguous partner PDF records (reasons: SERVICE_CODE_MISMATCH)

---

## Added Locations (0)

*(No added locations)*

---

## Removed Locations (5)

- `852GE3002` [順豐合作點] 合作點 天空之城 -- 荃灣西樓角路202-216號荃昌中心昌寧商場地下G21號鋪 天空之城*
- `H852PB71P` [順豐智能櫃] 自助櫃 小西灣富景花園商場 -- 小西灣富景花園商場地下*
- `H852UA60P` [順豐智能櫃] 自助櫃 元朗金龍樓商場(一號櫃) -- 元朗金龍樓商場地下走廊一號櫃*
- `H852UA84P` [順豐智能櫃] 自助櫃 元朗福星樓(365 Laundry) -- 元朗大陂頭徑14-24號福星樓地下洗衣店內*
- `H852UV03P` [順豐智能櫃] 自助櫃 錦田波地路101號(LaundrYup)(二號櫃) -- 元朗區錦田波地路101號地下(LaundrYup洗衣店)(二號櫃)*

---

## Updated Locations (0)

*(No updated locations)*
