# Browser Workflow

These steps apply when the parcel lookup runs in an authenticated web portal.

## Session setup

Follow the installed `browser-skill` instructions. Start a browser session in the existing profile so the portal can use an existing login. If the correct portal is already open and the user wants to reuse that tab, first follow the browser skill's tab-borrowing rules.

Before interacting, check the page:

1. Read the current page.
2. Confirm the page belongs to the configured portal and is not a phishing lookalike.
3. Confirm whether the user is signed in and whether the account phone is the requested phone.

## Human verification

The account owner enters:

- account password
- SMS verification code
- QR-login approval
- CAPTCHA response

Use the browser tool's human-help flow. Tell the user briefly which verification is needed. Do not request the credential in chat and do not inspect network traffic or page storage to recover it.

After human confirmation, re-read the page. If login still fails twice, stop rather than repeatedly triggering verification.

## Finding parcels

Prefer, in order:

1. A recipient-phone search provided by the portal.
2. A "my parcels", "package center", or equivalent list already associated with the signed-in account.
3. A local status filter on that account list.

Do not assume a fixed selector. Observe the live controls and look for semantic labels such as 收件手机号, 手机号, 查快递, 我的快递, 包裹, 在途, 已签收, 待取件.

When a list spans multiple pages:

- Continue until the requested statuses are exhausted.
- Stop at 100 records and ask whether to continue.
- Keep one record per carrier and tracking number.

## Required fields

Capture:

- carrier
- tracking number, if exposed
- raw status text
- latest event text
- latest event timestamp
- estimated delivery or pickup location, if exposed

Do not collect recipient street addresses, sender details, payment details, or unrelated order contents.

## Completion

Stop the browser session when done. Never save a screenshot of a page containing a phone number, address, pickup code, or QR login code.
