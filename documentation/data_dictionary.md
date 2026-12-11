# Data dictionary: final_clean

Sheet: final_clean
Rows: 499
Columns: 13

| Column | Meaning | Allowed values |
|---|---|---|
| contact_id | Unique ID from the source file | C followed by 4 digits |
| first_name_clean | First name, standard capitalization | Text |
| last_name_clean | Last name, standard capitalization | Text |
| email_clean | Lowercase email, spaces removed | Email address, or blank |
| phone_clean | Digits only, 10-digit Colombian format | 10 digits, or blank |
| country_clean | Standard country name | Colombia, Mexico, Peru, Spain, United States |
| city | City as recorded | Text, or blank |
| job_title | Job title as recorded | Text, or blank |
| signup_date_clean | Standardized signup date, format yyyy-mm-dd | Date, or "Ambiguous" |
| company_clean | Standard company name | 10 company names |
| status_clean | Standard status | Active, Inactive, Pending, Missing |
| reachability | Whether the contact has an email or a phone | Reachable, Unreachable |
| keep_flag | Result of the duplicate check | Keep (76), Unique (423) |