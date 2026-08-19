# Test report

Validated 2026-08-18.

## Automated tests

13/13 passing with Node.js 22:

- Persian and Arabic-Indic digit normalization
- Known Nowruz conversion: 1405/01/01 = 2026-03-21
- End-of-Shahrivar round trip
- Esfand leap-year validation
- Persian digit formatting
- Gregorian -> Jalali comparison against JavaScript ICU Persian calendar across 2000-2040 samples
- Jalali round trips across 1380-1420 month boundaries
- Monday native Date value loading
- Monday native Date value saving
- Date clearing
- Month navigation across Jalali year boundaries
- 42-cell month grid correctness
- Persian Saturday-first weekday alignment

## Live monday.com round-trip

Board: Kheraddaar (5102455949)
Item: انتخاب نام شرکت (3169852851)
Date column: date_mm6b3171

1. Verified original value was empty.
2. Converted Jalali 1405/06/31 to Gregorian 2026-09-22.
3. Wrote 2026-09-22 to the native monday Date column through the API.
4. Read it back and confirmed `2026-09-22`.
5. Cleared the test value.
6. Read it back and confirmed the original empty state was restored.

No production item data was left changed by the live test.