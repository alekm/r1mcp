# Entitlements

## License utilization is one call

```jsonc
POST /entitlements/utilizations/query   {"page": 1, "pageSize": 20}
-> {"licenseType": "APSW", "quantity": 338, "usedQuantity": 329,
    "remainingQuantity": 9, "assignedQuantity": 338}
```

Do not inventory devices and subtract — it is laborious and wrong.

- `GET /entitlements`: per-SKU detail (name, tier, quantity, effective and
  expiration dates, trial vs assigned, grace end)
- `GET /assignments/summaries`: MSP assignment

Both GETs are deprecated with a stated removal date of 08/31/2026, and the
December 2026 spec still lists them. Checked 2026-12-10:

- `GET /entitlements` still answers 200.
- `GET /assignments/summaries` returns `403 ENT-10000 "Access Denied"` on a
  non-MSP tenant. That is the tenant type, not removal.
- `POST /entitlements/query` with `{}` works, but its rows are **not** a drop-in
  replacement for `GET /entitlements`. They add `licenseType`, `status`,
  `usageType`, `isTrial`, `skuTier` and `licenseDesc`, and drop `assignedSku`,
  `mspSku`, `r1Sku`, `trialSku`, `tempLicense` and `historical`. Dates come back as
  Java `Date.toString()` text (`"Fri Jan 17 21:10:02 UTC 2025"`), not ISO 8601.
  The response declared `pageSize: 1` while returning 2 rows, so don't use that
  field to page.

## Body shapes

| Endpoint | Body |
|---|---|
| `/entitlements/banners/query` | `{"filters": {}}`. Without `filters` it is a **500** (null-pointer exception), not a 400 |
| `/entitlements/compliances/query` | `{}` works (re-checked 2026-12-10) |
| `/entitlements/availabilityReports/query` | requires `effectiveDate`, today or later |
| `/entitlements/mileageReports/query` | requires `usageType` |

`compliances` now returns rows under `data` (re-checked 2026-12-10). It used to
return them under a `compliances` key, so check for both. Earlier responses
contained `null` entries, so guard before dereferencing.

`GET /entitlements/licenseUsageReports` returns 400 `"Not a MSP"` on a non-MSP
tenant.
