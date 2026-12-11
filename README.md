# CRM Contact Cleanup

A portfolio project that cleans a messy contact list from a CRM export and prepares it for use. The data is fictional and was generated for this project. It contains no real customer information.

## What the project does

1. Imports 575 raw contact records.
2. Standardizes names, emails, phone numbers, countries, dates, statuses, and company names.
3. Finds and merges duplicate contacts, matching by email first and then by name and phone.
4. Flags missing data and ambiguous dates instead of guessing.
5. Documents every rule and check, so the results can be verified.

## Results

| Metric | Raw | Final |
|---|---|---|
| Total contacts | 575 | 499 |
| Duplicates removed | 0 | 76 |
| Missing emails | 17 | 15 |
| Missing phones | 156 | 128 |
| Unreachable contacts | — | 4 |
| Status labels | 9+ variants | 4 |
| Company names | 8 duplicate spellings | 10 |
| Ambiguous dates | — | 109 |

## Files

- `workbook/contacts_cleanup.xlsx`: the full workbook, with the raw data, the cleaning formulas, the lookup tables, the merge log, and the final list.
- `data/raw/contacts_raw.csv`: the original data, unchanged.
- `documentation/data_dictionary.md`: what each column in the final list means.
- `documentation/merge_rules.md`: the rules used for duplicates, names, emails, phones, countries, dates, statuses, and companies.
- `documentation/validation_checklist.md`: each check run on the data, with the expected and actual results.

## How to review the work

1. Open `contacts_cleanup.xlsx`.
2. Go to the **comparison** sheet to see the before-and-after numbers.
3. Go to the **merge_log** sheet to see every removed row and the contact it was merged into.
4. Read `documentation/validation_checklist.md` for the checks.

## Tools

- Microsoft Excel (Power Query for the import, formulas for the cleaning)