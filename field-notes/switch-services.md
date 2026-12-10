# Switch Services

## Switch objects use `deviceStatus`, not `status`

`.get("status")` returns `None` and reads like an API gap. Switches carry
`deviceStatus` (`ONLINE`), plus `model`, `family`, `firmwareVersion`,
`numOfPorts`, `cloudPort`, `switchMac`, `ipAddress`, `uptime`.

## `id` is the MAC, and `PUT` will not accept a serial

`GET /venues/{venueId}/switches/{switchId}` accepts either serial or MAC.
`PUT` accepts only the MAC — a serial returns
`400 SWITCH-10462 "ID in payload does not match switchId in URL"`.

## Port settings need the MAC; a serial returns an empty list

`GET /venues/{venueId}/switches/{switchId}/portSettings` (the venue-less
`/switches/{id}/portSettings` was removed in the December 2026 spec):

| `switchId` | Result |
|---|---|
| MAC `28:b3:71:3f:ce:bc` | 200, **60 rows**, one per port, full settings |
| serial `FMQ4242R01M` (same switch) | **200, `[]`** |

Verified 2026-12-10 on an ICX7550-48ZP. A serial does not 404. It returns an empty
list, which reads as "no ports configured", so always pass the MAC. (The older
note that this endpoint "returns overrides only and is usually empty" may have
been this same serial-vs-MAC trap.)

Port settings are not a port-to-device map. For that use
`POST /venues/switches/clients/query` (see view-model-resources.md).

## AAA servers

The venue-less `POST /venues/aaaServers/query` was removed in the December 2026
spec. Use the venue-scoped path, which works with any body, including `{}`
(verified 2026-12-10):

```
POST /venues/{venueId}/aaaServers/query   {}
```

Responses include a `password` field: the switch local admin password, in
plaintext. **Do not echo it into output, logs or tickets.** Even `{}` returns it,
so print only the fields you need.

`syncedPasswordSwitchCount` against `switchCountInVenue` shows switches that never
took a credential change.
