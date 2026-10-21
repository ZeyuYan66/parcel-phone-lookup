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

Use enrichment only when:

- the user has installed and configured the official Kuaidi100 Skill, or
- the user has configured a separate compliant API integration, and
- a carrier and tracking number have already been obtained from the authorized portal.

Call the official tracking-number lookup with the collected tracking number. Include the phone number only when the carrier API explicitly requires it. Before a call that can consume paid quota, ask for confirmation.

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
