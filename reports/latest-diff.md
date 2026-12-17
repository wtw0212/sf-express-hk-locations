# SF Express HK Location Sync Report

> **Last Updated**: `2026-12-17 12:59 (HKT UTC+8)`

---

## Summary

| Metric | Count |
| :--- | :--- |
| **Previous total** | 1621 |
| **Current total** | 1623 |
| **Stores** | 139 |
| **Lockers** | 1035 |
| **Partners** | 449 |
| **Added** | 3 |
| **Removed** | 1 |
| **Updated** | 1 |
| **Unchanged** | 1619 |

---

## Count Deltas

| Category | Previous | Current | Delta | Delta % | Baseline Source | Gate Result |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| total | 1621 | 1623 | +2 | +0.12% | previous_locations_feed | ✅ PASS |
| stores | 139 | 139 | +0 | +0% | previous_locations_feed | ✅ PASS |
| lockers | 1033 | 1035 | +2 | +0.19% | previous_locations_feed | ✅ PASS |
| partners | 449 | 449 | +0 | +0% | previous_locations_feed | ✅ PASS |
| tcCodes | 1617 | 1619 | +2 | +0.12% | previous_metadata.coverage.tc_record_count | ✅ PASS |
| enCodes | 1616 | 1618 | +2 | +0.12% | previous_metadata.coverage.en_record_count | ✅ PASS |

---

## Source Coverage & Status

| Metric | Value |
| :--- | :--- |
| TC API areas | 112/112 succeeded |
| EN API areas | 112/112 succeeded |
| TC unique codes | 1619 |
| EN unique codes | 1618 |
| Partner PDF HTTP Success | 8/8 |
| Partner PDF Parser Completed | 8/8 |
| Partner PDF Semantic Success | 5/8 |
| Partner PDF Quality Failures | 3 |
| Valid Partner PDF Records | 416 |
| Quarantined PDF Records | 11 |
| PDF Quarantine Ratio | 2.6% |
| SSR records | 190 |
| Bilingual match rate | 99.9% |
| District resolved | 1623 |
| District unresolved | 0 |
| With English data | 1618 |
| Missing English | 5 |

---

## Pipeline Execution Status

| Metric | Count |
| :--- | :--- |
| **Pipeline Blocking Errors** | 0 |
| **Pipeline Execution Warnings** | 5 |
| **Record Quality Warnings** | 244 |
| **Record Quality Info Flags** | 60 |
| **Record Quality Errors** | 0 |

---

## Record Quality Flags Summary

| Flag Type | Count |
| :--- | :--- |
| SOURCE_TC_EN_STREET_NUMBER_CONFLICT | 93 |
| ENGLISH_FIELD_CONTAINS_CJK | 85 |
| ADMIN_DISTRICT_ALIAS_APPLIED | 42 |
| SOURCE_TC_EN_UNIT_CONFLICT | 38 |
| SOURCE_TC_EN_BUSINESS_HOURS_CONFLICT | 20 |
| DUPLICATE_ADDRESS_SUFFIX | 10 |
| MISSING_ENGLISH_RECORD | 5 |
| SOURCE_FORMATTING_ARTIFACT | 4 |
| MISSING_COORDINATES | 4 |
| SUBDISTRICT_ADDRESS_CONFLICT | 3 |

---

## Pipeline Execution Warnings (5)

- ⚠️ Partner PDF overall quarantine ratio 2.6% exceeds warning threshold 1% (11/427 quarantined)
- ⚠️ Partner PDF 'OK_KLN_TC' quarantine ratio 6.7% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_HK_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_NT_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Quarantined 4 corrupted or ambiguous partner PDF records (reasons: SERVICE_CODE_MISMATCH)

---

## Added Locations (3)

- `H852CD28P` [順豐智能櫃] 自助櫃 順利紀律部隊宿舍三樓平台 -- 順利紀律部隊宿舍三樓平台(近第3座)(只供住戶使用)*
- `H852CH29P` [順豐智能櫃] 自助櫃 秀茂坪紀律部隊宿舍 -- 秀茂坪紀律部隊宿舍地下(只供住戶使用)*
- `H852D057P` [順豐智能櫃] 自助櫃 荔景紀律部隊宿舍 -- 荔景紀律部隊宿舍二樓平台(近第3座)(只供住戶使用)*

---

## Removed Locations (1)

- `H852Z004P` [順豐智能櫃] 自助櫃 順豐大廈9樓IT簡版櫃(只限指定人仕使用) -- 123青衣航運路36號順豐大廈9樓IT簡版櫃(只限指定人仕使用)*

---

## Updated Locations (1)

- `H852CD13P` 自助櫃 順利紀律部隊宿舍地下
  - name: `"自助櫃 彩虹順利紀律部隊宿舍"` -> `"自助櫃 順利紀律部隊宿舍地下"`
  - name_en: `"Next to Lift Lobby, G/F, Shun Lee Disciplined Services Quarters, 32 Lee On Road, Choi Hung, Kowloon(Residentsonly)*"` -> `"G/F Shun Lee Disciplined Services Quarters"`
