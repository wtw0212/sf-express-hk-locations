# SF Express HK Location Sync Report

> **Last Updated**: `2026-12-22 13:53 (HKT UTC+8)`

---

## Summary

| Metric | Count |
| :--- | :--- |
| **Previous total** | 1623 |
| **Current total** | 1622 |
| **Stores** | 139 |
| **Lockers** | 1036 |
| **Partners** | 447 |
| **Added** | 2 |
| **Removed** | 3 |
| **Updated** | 1 |
| **Unchanged** | 1619 |

---

## Count Deltas

| Category | Previous | Current | Delta | Delta % | Baseline Source | Gate Result |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| total | 1623 | 1622 | -1 | -0.06% | previous_locations_feed | ✅ PASS |
| stores | 139 | 139 | +0 | +0% | previous_locations_feed | ✅ PASS |
| lockers | 1035 | 1036 | +1 | +0.1% | previous_locations_feed | ✅ PASS |
| partners | 449 | 447 | -2 | -0.45% | previous_locations_feed | ✅ PASS |
| tcCodes | 1619 | 1618 | -1 | -0.06% | previous_metadata.coverage.tc_record_count | ✅ PASS |
| enCodes | 1618 | 1617 | -1 | -0.06% | previous_metadata.coverage.en_record_count | ✅ PASS |

---

## Source Coverage & Status

| Metric | Value |
| :--- | :--- |
| TC API areas | 112/112 succeeded |
| EN API areas | 112/112 succeeded |
| TC unique codes | 1618 |
| EN unique codes | 1617 |
| Partner PDF HTTP Success | 8/8 |
| Partner PDF Parser Completed | 8/8 |
| Partner PDF Semantic Success | 5/8 |
| Partner PDF Quality Failures | 3 |
| Valid Partner PDF Records | 416 |
| Quarantined PDF Records | 11 |
| PDF Quarantine Ratio | 2.6% |
| SSR records | 190 |
| Bilingual match rate | 99.9% |
| District resolved | 1622 |
| District unresolved | 0 |
| With English data | 1617 |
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
| SOURCE_TC_EN_STREET_NUMBER_CONFLICT | 93 |
| ENGLISH_FIELD_CONTAINS_CJK | 84 |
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

- ⚠️ Partner PDF overall quarantine ratio 2.6% exceeds warning threshold 1% (11/427 quarantined)
- ⚠️ Partner PDF 'OK_KLN_TC' quarantine ratio 6.7% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_HK_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_NT_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Quarantined 4 corrupted or ambiguous partner PDF records (reasons: SERVICE_CODE_MISMATCH)

---

## Added Locations (2)

- `H852EX01P` [順豐智能櫃] 自助櫃 中環海濱活動空間AIA嘉年華(1號櫃) -- 中環海濱活動空間AIA嘉年華 1號櫃
- `H852EX02P` [順豐智能櫃] 自助櫃 中環海濱活動空間AIA嘉年華(2號櫃) -- 中環海濱活動空間AIA嘉年華 2號櫃

---

## Removed Locations (3)

- `852B3001` [順豐合作點] 合作點 淘寶集運自提點 -- 九龍大角咀鐵樹街7號金旺閣11號鋪(富多來商場一期公園仔對面) 淘寶集運自提點**
- `852LA3008` [順豐合作點] 合作店 GS集運王瑞景大廈 -- 葵涌和宜和道瑞景大廈商場一樓13號鋪(GS集運王瑞景大廈)*
- `H852BA58P` [順豐智能櫃] 自助櫃 深水埗石硤尾街(洗衣點) -- 石硤尾石硤尾街12號B號鋪(洗衣點)*

---

## Updated Locations (1)

- `852PCL` 柴灣國貿中心順豐站
  - business_hours_en: `"Mon to Fri 11:00-21:00; Sun & Public Holidays Closed; Sat 12:00-20:00"` -> `"Mon to Fri 12:00-21:00; Sun & Public Holidays Closed; Sat 12:00-20:00"`
  - quality_flags: -SOURCE_TC_EN_BUSINESS_HOURS_CONFLICT
