# SF Express HK Location Sync Report

> **Last Updated**: `2026-12-09 18:13 (HKT UTC+8)`

---

## Summary

| Metric | Count |
| :--- | :--- |
| **Previous total** | 1624 |
| **Current total** | 1623 |
| **Stores** | 139 |
| **Lockers** | 1035 |
| **Partners** | 449 |
| **Added** | 0 |
| **Removed** | 1 |
| **Updated** | 2 |
| **Unchanged** | 1621 |

---

## Count Deltas

| Category | Previous | Current | Delta | Delta % | Baseline Source | Gate Result |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| total | 1624 | 1623 | -1 | -0.06% | previous_locations_feed | ✅ PASS |
| stores | 139 | 139 | +0 | +0% | previous_locations_feed | ✅ PASS |
| lockers | 1035 | 1035 | +0 | +0% | previous_locations_feed | ✅ PASS |
| partners | 450 | 449 | -1 | -0.22% | previous_locations_feed | ✅ PASS |
| tcCodes | 1620 | 1619 | -1 | -0.06% | previous_metadata.coverage.tc_record_count | ✅ PASS |
| enCodes | 1618 | 1617 | -1 | -0.06% | previous_metadata.coverage.en_record_count | ✅ PASS |

---

## Source Coverage & Status

| Metric | Value |
| :--- | :--- |
| TC API areas | 112/112 succeeded |
| EN API areas | 112/112 succeeded |
| TC unique codes | 1619 |
| EN unique codes | 1617 |
| Partner PDF HTTP Success | 8/8 |
| Partner PDF Parser Completed | 8/8 |
| Partner PDF Semantic Success | 5/8 |
| Partner PDF Quality Failures | 3 |
| Valid Partner PDF Records | 417 |
| Quarantined PDF Records | 11 |
| PDF Quarantine Ratio | 2.6% |
| SSR records | 190 |
| Bilingual match rate | 99.9% |
| District resolved | 1623 |
| District unresolved | 0 |
| With English data | 1617 |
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
| ENGLISH_FIELD_CONTAINS_CJK | 86 |
| ADMIN_DISTRICT_ALIAS_APPLIED | 42 |
| SOURCE_TC_EN_UNIT_CONFLICT | 38 |
| SOURCE_TC_EN_BUSINESS_HOURS_CONFLICT | 20 |
| DUPLICATE_ADDRESS_SUFFIX | 10 |
| MISSING_ENGLISH_RECORD | 6 |
| SOURCE_FORMATTING_ARTIFACT | 4 |
| MISSING_COORDINATES | 4 |
| SUBDISTRICT_ADDRESS_CONFLICT | 2 |

---

## Pipeline Execution Warnings (5)

- ⚠️ Partner PDF overall quarantine ratio 2.6% exceeds warning threshold 1% (11/428 quarantined)
- ⚠️ Partner PDF 'OK_KLN_TC' quarantine ratio 6.7% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_HK_TC' quarantine ratio 4.5% exceeds warning threshold 1%
- ⚠️ Partner PDF 'ASP_NT_TC' quarantine ratio 4.8% exceeds warning threshold 1%
- ⚠️ Quarantined 4 corrupted or ambiguous partner PDF records (reasons: SERVICE_CODE_MISMATCH)

---

## Added Locations (0)

*(No added locations)*

---

## Removed Locations (1)

- `852TA3003` [順豐合作點] 合作店 揚壹物流統一中心 -- 金鐘道95號統一中心2樓2041鋪 揚壹物流統一中心 (15:00-16:00午休)*

---

## Updated Locations (2)

- `852AB2002` 便利店 富亨商場地下16號鋪OK
  - business_hours: `"00:00-00:00 周六:00:00-00:00 周日:00:00-00:00 節假日:00:00-00:00"` -> `"07:00-23:00 周六:07:00-23:00 周日:07:00-23:00 節假日:07:00-23:00"`
  - business_hours_en: `"00:00-00:00"` -> `"07:00-23:00"`
- `852TA2008` 便利店 金鐘廊OK便利店
  - business_hours: `"07:00-21:00 周六:08:00-21:00 周日:08:00-00:00"` -> `"07:00-20:00 周六:07:00-20:00 周日:08:00-18:00 節假日:08:00-18:00"`
  - business_hours_en: `"07:00-21:00"` -> `"07:00-20:00"`
