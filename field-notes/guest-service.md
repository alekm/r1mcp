# Guest Service

## `POST /portalServiceProfiles/query` needs `filters` and rejects `fields`

```jsonc
{"filters": {}}   -> 200
```

An empty `filters` object is the whole requirement. Sending `fields` is rejected
with `400 GUEST-400000`; paging or sort keys without `filters` are rejected too.

This endpoint declares a shared generic query schema advertising ~24 properties,
and accepts only a subset — see GENERAL.md §7.

Response is `content` + `paging`, with the total nested at `paging.totalCount`.

The bare `GET /portalServiceProfiles`, `/networks` and `/tags` list endpoints were
removed in the December 2026 spec. This query is now the only way to list them.
