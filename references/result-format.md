# Result Format

Keep the portal's original wording for facts. Normalize the category labels only.

## Status classes

Read the latest event in full. A negation such as “未签收” or “not delivered” cannot confirm delivery. Give explicit failures and returns priority. Classify 已签收, 本人签收, 已代收, 已取件, 已妥投 or delivered as delivered when affirmative.

Treat terms such as 已揽收, 运输中, 派送中, 待取件, 已到达, or out for delivery as in transit.

Put returned, refused, failed delivery, suspected loss, or other actionable records in a separate "需关注" section when they appear.

Use "未知" when the source does not expose enough information to classify the record.

## Deduplication

Use the normalized tracking number plus carrier as the primary key.

If the tracking number is unavailable, combine the source, carrier, sender or merchant label, and latest event text cautiously. Do not merge records merely because their status text matches.

If the same parcel appears once in transit and once with a newer delivered event, keep the newest record.

## Presentation

Start with a one-line summary containing:

- masked phone number
- data source
- query time
- counts by status

Then show:

1. 在途
2. 已签收
3. 需关注 or 未知, when present

Use a small table with carrier, tracking number, latest status, timestamp, and ETA or pickup information.

Do not add delivery dates that the source does not provide. If a timestamp or tracking number is missing, display "未提供".

End with a short coverage note when appropriate:

```text
该结果仅包含当前授权账号和查询网页可见的包裹；未出现不代表不存在。
```
