# Merge and cleaning rules

Project: CRM contact cleanup

## 1. Duplicates

- **Email match first:** Two rows are duplicates when their cleaned email (lowercase, spaces removed) is the same.
- **Name and phone match second:** If the email is missing, or does not match, two rows are duplicates when first name, last name, and cleaned phone are the same. Rows with no phone are not checked this way.
- **Which row to keep:** Keep the row with the lower contact_id. Every other row in the group is marked Remove.
- **Copies are checked first:** Before removal, each copy was compared with its keeper. If a copy had more filled-in fields, it would have been flagged for review. The check found none.
- **Log:** Every removed row is listed in the merge_log sheet, with the contact_id it was merged into.

## 2. Names

- First and last names are trimmed of extra spaces and given standard capitalization.

## 3. Emails

- Emails are trimmed and lowercased.
- Missing emails are left blank and not deleted.
- Emails without an @ sign are flagged in the email_check column.

## 4. Phones

- Spaces, parentheses, dashes, periods, and the + sign are removed.
- A leading 57 (Colombia country code) is removed when the number has 12 digits.
- Missing phones are left blank and not deleted.

## 5. Countries

- Country names are lowercased and matched against the country lookup table.
- Each variant (for example, "Col.", "COLOMBIA", "CO") maps to one standard name: Colombia, Mexico, Peru, Spain, or United States.
- Any variant not in the lookup table is labelled "NO ENCONTRADO" and would be reviewed.

## 6. Dates

- ISO dates (2023-05-25) are converted directly.
- Month-name dates (25-May-2023) are converted using the month lookup table.
- Slash dates are converted when one number is above 12:
  - If the first number is above 12, it is the day (DD/MM).
  - If the second number is above 12, it is the month (MM/DD).
- Slash dates where both numbers are 12 or lower are labelled **Ambiguous**. They are not guessed.
- The standard display format is yyyy-mm-dd.

## 7. Status

- Status is trimmed and given standard capitalization: Active, Inactive, Pending.
- A blank status is labelled "Missing".

## 8. Company

- Commas and periods are replaced with spaces, extra spaces are removed, and each word is capitalized.
- Variants such as "Acme, Ltd" and "Acme Ltd" are merged into one name.

## 9. Reachability

- A contact with no email and no phone is labelled **Unreachable**.
- Unreachable contacts are kept and flagged. They are not deleted.