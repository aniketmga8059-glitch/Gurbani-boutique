LADIES BOUTIQUE BILLING - FIRST VERSION

Files:
- index.html: billing application
- manifest.json: Android install metadata
- sw.js: basic offline cache

How to use:
1. Upload all 3 files to a HTTPS static host (GitHub Pages is a free option).
2. Open the hosted URL in Chrome on Android.
3. Chrome menu (three dots) > Add to Home screen / Install app.
4. Open Shop Settings and enter boutique name, address, phone and GSTIN if applicable.
5. Add products, create bills, and use Print / Save PDF.

Important limitations:
- This first version stores bills/products in the same browser on the same phone (localStorage).
- It does NOT yet sync to cloud or share data across devices.
- Export Backup regularly from Shop Settings. Restore the JSON backup if needed.
- GST is calculated using the selected item rate. Confirm correct HSN, tax rate, invoice format and compliance with the shop's accountant before using it for official GST invoicing.
- No inventory, returns, supplier ledger, staff login or online backup in this version.

Future updates:
Replace the hosted files with the updated version. The app shell can update on refresh, but keep backups before any major update.
