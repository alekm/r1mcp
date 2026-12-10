# DPSK Service

## Pool `type`: `DPSK` or `DPSK_LITE`

Added in the December 2026 spec on the pool schemas (`/dpskServices`,
`/templates/dpskServices`). The spec gives the enum and no description.

`DPSK_LITE` stores the passphrases on the AP, so DPSK authentication keeps
working through a short loss of connectivity to R1. A standard `DPSK` pool
authenticates through the cloud. (Product behavior as stated by the operator.)

Verified 2026-12-10 against a Lite pool created in the UI:

- `type` comes back on `POST /dpskServices/query` (body `{}`) and on
  `GET /dpskServices/{poolId}`.
- A Lite pool has **no identity group**: `identityGroupId` and `identityId` are
  `null`. A standard pool carries both. Code that follows a pool to its identity
  group must handle the null.
- Passphrases read the same way as on a standard pool:
  `passphrases/query` with 1-indexed `page`/`pageSize`, the same row fields
  (including plaintext `passphrase`, so use `count_only`).

### Lite passphrases cannot be edited, only created and deleted

Verified 2026-12-10 on a throwaway passphrase in a Lite pool:

| Call | HTTP | Activity | Stored |
|---|---|---|---|
| `POST …/passphrases` (username, email, phone, passphrase) | 202 | SUCCESS | as sent |
| `PATCH …/passphrases/{id}` `{email}` | **202** | **FAIL** `DPSK-10036` | unchanged |
| `PATCH` `{phoneNumber}` | 202 | FAIL `DPSK-10036` | unchanged |
| `PATCH` `{passphrase}` | 202 | FAIL `DPSK-10036` | unchanged |
| `PUT` whole object | 202 | FAIL `DPSK-10036` | unchanged |
| `POST …/passphrases/{id}/devices` `["<mac>"]` | 202 | SUCCESS | MAC recorded in R1 only (see below) |
| `DELETE …/passphrases` `["<id>"]` | 202 | SUCCESS | gone (404) |

The FAIL reason, from the activity's `errors[].message`: `"Modification to DPSK
passphrases (<id>) not allowed for DPSK Lite"`. **Every edit is accepted with a
202 and rejected asynchronously**, so code that stops at the 202 will report a
contact change or rotation that never happened. Rotating a Lite key means delete
and recreate.

**`DPSK-10036` also rides on the successes.** The device bind and the delete both
resolved `SUCCESS` with `errors: [{"code": "DPSK-10036"}]` and no message. The
code with no message is noise; the same code with a message is the real
rejection. Branch on `status` (GENERAL.md §1).

**Device binding means nothing on a Lite pool, and the API does not say so.**
Lite passphrases live on the AP unbound (operator-stated product behavior), so
there is nothing on the AP for a MAC binding to apply to. The API still accepts
`POST …/devices`, reports `SUCCESS`, and lists the MAC on `GET …/devices` with
`deviceConnectivity: "CONFIGURED"`. That is a cloud-side record with no effect on
authentication. Do not bind devices to a Lite passphrase, and do not read a Lite
key's device list as an enforced binding.

None of the activities had a `DEVICE` step, so the API shows nothing about the
keys reaching the APs.

### Body shapes

- **Phone numbers are validated against real numbering plans.** `+15555550101`
  returns a synchronous `400 GENERAL-010 "Invalid format for phone number"`;
  `+12025550101` is accepted. For test data use a real area code with the
  fictional `555-01xx` range.
- `DELETE /dpskServices/{poolId}/passphrases` and
  `POST …/passphrases/{id}/devices` take a **bare JSON array**, not an object.
- `passphrases/query` honors `fields`: listing `id`, `username`, `email`,
  `phoneNumber`, `numberOfDevices`, `vlanId` and `createdDate` leaves the
  plaintext `passphrase` out of every row.

Not yet checked: which pool settings Lite rejects, any limit on passphrase count,
whether `type` can change after the pool is created, and whether a Lite pool's
settings (as opposed to its passphrases) can be edited.

## `autoNotificationsEnabled` mails the passphrase in clear on every update

A pool-level flag on `/dpskServices/{poolId}`. While it is true, **updating a
passphrase sends that passphrase to the resident in plaintext**, over both email
and SMS, to whatever contact sits on the passphrase record. There is no
per-request suppression — the caller cannot opt out of it for a single write.

The stock templates interpolate the value directly. Scope
`dpsk.passphrase.notification.email`, template
`dpsk.passphrase.notification.default.en_us.email`:

> Personal Password: `${passphrase}`

The `…en_us.sms` template under scope `dpsk.passphrase.notification.sms` does the
same. **Read the flag before any passphrase write**, and treat a rotation on a
pool with it enabled as an action that discloses a secret over an unencrypted
channel.

Verified 2026-09-04 by reading the tenant's own message templates, which is
read-only and mails nobody — do that rather than sending to a test mailbox. The
pool checked had the flag `false`, so this is the template text plus the flag
semantics, not an observed delivery. Templates are tenant data and can be
customized, so this is a per-tenant check, not a one-time fact.

## `passphrases/query` hands back plaintext passphrases you did not ask for

Every row from `POST /dpskServices/{poolId}/passphrases/query` carries the
**`passphrase` value itself**, alongside `createdDate`, `devices`, `email`, `id`,
`identityGroupId`, `identityId`, `isReferenced`, `phoneNumber` and `username`.

So any sweep of a pool pulls every resident's secret into whatever is holding the
response — 108 rows in a single page on the tenant this was verified against.
Pin `fields` to the columns you actually need when you only want metadata, and do
not log, cache or echo the raw response. Note that `fields` is silently dropped
if the endpoint does not recognize a name (GENERAL.md §3), so check what came
back rather than assuming the projection applied.

## Passphrase length is 8-63, and the two failures look nothing alike

Verified 2026-09-04 against a pool declaring `passphraseLength: 8`:

| Submitted | HTTP | Activity | Stored |
|---|---|---|---|
| 7 chars, or empty | **400** `DPSK-032` | — | unchanged |
| 8 chars (exactly the pool minimum) | 202 | SUCCESS | verbatim |
| 9, 16, 32, 63 chars | 202 | SUCCESS | verbatim |
| **64, 65, 100, 200 chars** | **202** | **FAIL** `DPSK-10032` | **unchanged** |

Below the minimum is a synchronous 400 you cannot miss. **Over-length is a 202
that resolves to an activity `FAIL` and leaves the old value in place** — the
trap in GENERAL.md §1, on the write you are most likely to be making.

The maximum of 63 is documented nowhere. The pool declares `passphraseLength` as
a minimum and no maximum at all; the bound surfaces only in the activity's
`errors[].message`, as `"Size must be between 8 and 63"`. There is no silent
substitution at either bound — a value that is accepted is stored verbatim.

## `PATCH` on a passphrase preserves the bound devices (standard pools)

Changing the value does not unbind anything. Verified by binding two MACs to a
throwaway passphrase, `PATCH`ing with `{ passphrase }` alone, polling the
activity to `SUCCESS` and re-reading the device list: both still bound, and the
read-back matched the submitted value exactly.

A rotation is a value change, not a re-onboarding — so it does not need to be
paired with re-adding devices.
