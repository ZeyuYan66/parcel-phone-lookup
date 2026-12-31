# Provider Adapters

This project does not bundle private platform APIs. It uses a web portal the user is already authorized to access.

## Generic authorized portal

Set `portal_url` in `config.local.json` to the portal's public web entry point. The lookup opens it in the current browser profile and waits for the user to complete authentication.

The portal needs a browser-accessible account package list or a recipient-phone search. App-only and mini-program-only flows need an equivalent web page before they can be used.

## Cainiao / Taobao

The Cainiao login page is a known initial entry point:

```text
https://consumer.cainiao.com/
```

The availability of a phone search or aggregate package list depends on the account, region, and current web rollout. Navigate through the visible interface instead of assuming a fixed destination URL. If the flow requires a mobile app or QR approval that cannot complete on the current machine, stop and explain the limitation.

## Kuaidi100 enrichment

The official Kuaidi100 Skill and MCP Server query logistics by tracking number. A phone number is not a universal phone-only parcel search key there.

Skip enrichment unless all three conditions hold.

- `enable_kuaidi100_enrichment` is explicitly true.
- The user configured and authorized the provider.
- The portal returned both carrier and tracking number.

Send the tracking number. If a provider also needs a phone number, obtain explicit consent before sharing it. Confirm any charge first.

If enrichment is unavailable, present the portal data without inventing missing events.

## Provider failures

Report the exact class of failure:

- login required or login expired
- verification needed
- phone search unavailable
- no matching records in the source
- carrier or tracking number missing
- quota exhausted
- platform access refused

Do not use public scraping, carrier-by-carrier probing, or unofficial phone reverse-lookup endpoints as fallbacks.
