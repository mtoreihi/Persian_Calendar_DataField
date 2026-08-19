# Monday Shamsi Due Date

Private monday.com UI for board `Kheraddaar` (`5102455949`).

- User selects a Jalali/Persian date.
- The UI converts it to Gregorian ISO format.
- Native monday Date column `date_mm6b3171` remains the system of record.
- Native reminders, deadline calculations, sorting and calendar integrations continue to use a real monday Date value.

The implementation branch is intentionally isolated from the legacy Garmin project code.