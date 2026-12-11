# Validation checklist

Project: CRM contact cleanup
Source: contacts_raw.csv (fictional data, 575 rows)
Output: final_clean sheet (499 rows)

| # | Check | Expected | Actual | Result |
|---|---|---|---|---|
| 1 | Total rows in raw data | 575 | 575 | Pass |
| 2 | Duplicate groups found by email | 74 pairs (148 rows) | 148 rows | Pass |
| 3 | Duplicate groups found by name and phone, with no email | 2 pairs (4 rows) | 4 rows | Pass |
| 4 | Keep + Remove + Unique = total | 575 | 76 + 76 + 423 = 575 | Pass |
| 5 | Rows in final list (Keep + Unique) | 499 | 499 | Pass |
| 6 | Merge log rows | 76 | 76 | Pass |
| 7 | Completeness test: copies more complete than their keeper | 0 | 0 | Pass |
| 8 | Missing emails, raw vs final | 17 → 15 | 17 → 15 | Pass |
| 9 | Missing phones, raw vs final | 156 → 128 | 156 → 128 | Pass |
| 10 | Unreachable contacts (no email and no phone) | 4 | 4 | Pass |
| 11 | Countries not in lookup table | 0 | 0 | Pass |
| 12 | Date formats, raw data | ISO + Slash + Month = 575 | 129 + 306 + 140 = 575 | Pass |
| 13 | Dates with unknown format | 0 | 0 | Pass |
| 14 | Slash dates converted or flagged | 306 | 180 converted + 126 ambiguous = 306 | Pass |
| 15 | Ambiguous dates in final list | 109 | 109 | Pass |
| 16 | Status labels in final list | 4 labels, total 499 | Active 228, Inactive 148, Missing 62, Pending 61 = 499 | Pass |
| 17 | Company names in final list | 10 names, none missing | 10 names, 499 filled | Pass |
| 18 | Formula errors in Clean sheet | 0 | 0 | Pass |

## Notes on checks

- **Empty text in email cell (C0443):** The email cell holds an empty text value, not a space. Excel's completeness count treats it as filled, which made the row score one point higher than its duplicate. The trimmed count in `completeness` ignores it. The space-only check on the Audit sheet doesn't catch empty text cells, so this case is documented here.
- **Ambiguous dates:** Slash dates where both numbers are 12 or lower are labelled "Ambiguous" and not guessed. In the final list, 109 remain ambiguous; the other 17 were removed as duplicates.