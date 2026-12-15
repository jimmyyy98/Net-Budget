JAMES NET BUDGET - STARTER PWA

This is a first functional prototype. It stores information in this browser on this device using localStorage. It does not yet sync between devices or use a cloud database.

To install on Android:
1. Host this folder on an HTTPS static host (for example, a static site host).
2. Open the resulting HTTPS URL in Chrome on your Android phone.
3. Use Chrome menu > Install app or Add to Home screen.

Important limitations in this prototype:
- Australian tax calculation is an estimate for the selected resident tax brackets and does not include offsets, HELP debt, Medicare levy surcharge, deductions or special circumstances.
- Existing loan balances were not visible in the supplied spreadsheet, so they start at zero and can be edited by deleting/re-adding entries.
- Savings transfers are manually reflected by updating balances (transaction history is a planned next improvement).
- Weekly adjustments are recorded but a date-by-date pay-cycle forecast is a planned next improvement.
- Export/import backup, authentication, Supabase sync, and multi-device access are not yet implemented.
