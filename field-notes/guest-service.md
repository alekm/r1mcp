# Guest Service

## `POST /portalServiceProfiles/query` is now an ordinary query

Re-checked 2026-12-10 against the December 2026 spec. The restrictions recorded
earlier no longer hold:

| Body | Before | Now |
|---|---|---|
| `{}` | 400 `GUEST-400000` (`filters` required) | 200 |
| `{"page": 1, "pageSize": 10}` | 400 | 200 |
| `{"filters": {}, "fields": ["id", "name"]}` | 400 (`fields` rejected) | 200, projection applied |

The response shape changed too: it is now `data` + top-level `totalCount`, where
before it was `content` + `paging.totalCount`. Code written against the old shape
now reads zero rows without an error.

The bare `GET /portalServiceProfiles`, `/networks` and `/tags` list endpoints were
removed in the December 2026 spec. This query is now the only way to list them.
