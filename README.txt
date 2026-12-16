GURBANI BOUTIQUE BILLING - VERSION 2

Update included:
- Bill History now has a Delete button for each saved bill.
- Confirmation appears before permanent deletion.
- Service worker cache version bumped to v2.

Update live GitHub Pages:
1. Export a backup from Shop Settings before updating.
2. In the repository, replace index.html with this version and commit.
3. Replace sw.js with this version and commit.
4. Refresh the live app. If the old version remains, close the app and reopen in Chrome after clearing cached site data.

Existing bills are stored in localStorage on that same device/browser and same website origin. This update does not intentionally clear them.

UPI note:
This version does not yet verify UPI payments. A QR scan alone cannot prove that money arrived. Automatic PAID status requires a merchant payment provider integration with a secure backend and verified payment webhook/API.
