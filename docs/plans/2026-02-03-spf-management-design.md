# SPF & DMARC Management Tool — Design Document

## Goal

A Jupyter notebook that uses the CSC Global Domain Manager API to manage null SPF records across subdomains, audit apex domain mail posture, and verify DMARC external reporting configuration.

## Architecture

Interactive Jupyter notebook with sequential cells: configure, fetch, analyse, review, apply. All API interaction goes through `requests`. External DNS lookups use Cloudflare DNS-over-HTTPS (no extra dependencies). User reviews a dry-run summary before any changes are submitted.

## Tech Stack

- Python 3
- `requests` (CSC API + Cloudflare DoH)
- Jupyter notebook
- `getpass` for credential input

---

## Notebook Structure

### Cell 1 — Configuration

Credentials prompted at runtime via `getpass` (never stored in notebook output):

```python
from getpass import getpass

api_key = getpass("API Key: ")
bearer_token = getpass("Bearer Token: ")
```

User-configurable settings:

```python
# Zone selection — list of zone names, or ["*"] for all
zone_names = ["example.com", "example.co.uk"]

# Action flags
create_null_spf_records = True           # Add/remove null SPF on subdomains
remediate_softfail_spf = False           # Change v=spf1 ~all to v=spf1 -all
create_missing_dmarc = False             # Add DMARC records using template
create_dmarc_verification_records = False # Add verification records on managed zones

# DMARC template (used when create_missing_dmarc = True)
dmarc_template = "v=DMARC1; p=reject; sp=reject; rua=mailto:dmarc@reporting.example.com"

# Optional edit metadata (applied to every edit in the batch)
change_id = ""
edit_comments = ""
```

### Cell 2 — API Client & Fetch Zones

**API client:** Helper functions for authenticated requests to the CSC API.

- Base URL: `https://apis.cscglobal.com/dbs/api/v2`
- Headers: `apikey: <api_key>`, `Authorization: Bearer <bearer_token>`

**Fetch zones:** `GET /zones` with `size=100` and pagination. If specific zone names are provided (not `*`), use the filter parameter: `filter=zoneName=in=(name1,name2)`.

Paginate until all matching zones are retrieved.

### Cell 3 — Analysis Engine

For each zone, build an analysis result containing:

#### Subdomain identification

A subdomain is any unique `key` value from A, AAAA, or CNAME records, excluding `@` (the apex).

#### Subdomain SPF classification

For each subdomain, check TXT records where `value` starts with `v=spf1`:

| Category | Criteria | Action |
|---|---|---|
| **Mail-enabled SPF** | Has SPF with includes/permits (not just `-all` or `~all`) | Never touch |
| **Null SPF (hard)** | Value is exactly `v=spf1 -all` | No action needed |
| **Null SPF (soft)** | Value is exactly `v=spf1 ~all` | Optional harden to `-all` |
| **Missing SPF** | No SPF TXT record | Add `v=spf1 -all` |

Compute proposed changes:

- **To Add:** Subdomains with A/AAAA/CNAME but no SPF record — ADD `v=spf1 -all`
- **To Harden:** Subdomains with `v=spf1 ~all` — EDIT to `v=spf1 -all` (only if `remediate_softfail_spf = True`)
- **To Remove (PURGE):** Existing `v=spf1 -all` TXT records on keys that no longer have any A, AAAA, or CNAME record

#### Apex mail posture (report only)

Check the apex (`@`) for:

- **SPF:** Present or missing. If present, null (`v=spf1 -all`) or mail-enabled.
- **MX:** Present or missing. If present, null MX (`0 .`) or real mail servers.
- **DMARC:** Present or missing at `_dmarc`. If present, extract policy (`p=` value).

Non-mail-enabled apex domains should ideally have null MX, null SPF, and DMARC with `p=reject`. Flag any gaps.

#### DMARC external reporting verification

1. Parse `_dmarc` TXT records for `rua=` and `ruf=` mailto addresses (may be comma-separated).
2. For each reporting address, extract the destination domain.
3. Check for the verification record: `<source-zone>._report._dmarc.<destination-domain> TXT "v=DMARC1;"`
   - **Managed zone:** Look up directly in fetched zone data.
   - **External domain:** Query Cloudflare DoH: `GET https://cloudflare-dns.com/dns-query?name=<record>&type=TXT` with `Accept: application/dns-json`.
4. Report status: EXISTS or MISSING, and whether managed or external.

### Cell 4 — Dry-Run Summary

Display the full analysis regardless of action flags.

#### Per-zone subdomain stats table

```
Zone              Subdomains  Mail SPF  Null SPF  Soft SPF  Missing  To Add  To Harden  To Remove
──────────────────────────────────────────────────────────────────────────────────────────────────
example.com       42          3         25        5         9        9       5*         0
example.co.uk     17          1         12        0         4        4       0          2
──────────────────────────────────────────────────────────────────────────────────────────────────
Total             59          4         37        5         13       13      5*         2

* To Harden only applied if remediate_softfail_spf = True
```

#### Apex mail status per zone

```
Zone: example.com
  Apex Mail: ENABLED (SPF: v=spf1 include:..., MX: 2 records, DMARC: p=quarantine)

Zone: parked-domain.com
  Apex Mail: NOT CONFIGURED
    Missing: Null MX, Null SPF, DMARC p=reject
```

#### DMARC external reporting verification

```
DMARC External Reporting Verification:
  example.com -> reports to dmarc@monitoring.com (managed)
    OK  example.com._report._dmarc.monitoring.com EXISTS
  other.com -> reports to dmarc@extprovider.com (external)
    OK  other.com._report._dmarc.extprovider.com EXISTS (via DoH)
  third.com -> reports to dmarc@extprovider.com (external)
    MISSING  third.com._report._dmarc.extprovider.com (via DoH) — requires manual action
```

#### Active flags summary

Show which flags are enabled and the total number of edits that will be submitted.

### Cell 5 — Confirm & Apply

1. Prompt user for confirmation before submitting.
2. Build the `POST /zones/edits` payload — one API call per zone with all edits for that zone.
3. Each edit object includes:
   - `zoneName`, `recordType`, `action` (ADD/EDIT/PURGE)
   - `currentKey`, `currentValue`, `currentTtl` (for EDIT/PURGE)
   - `newKey`, `newValue`, `newTtl` (for ADD/EDIT)
   - `changeId` and `comments` (if configured)
4. Display results per zone: success/failure, number of edits applied.

---

## Edge Cases

- **Pagination:** Follow pages until all zones retrieved. Use `size=100`.
- **Duplicate subdomains:** A key appearing in both A and CNAME (or A and AAAA) is counted once.
- **Wildcard records:** `*` keys are ignored for null SPF purposes — wildcard SPF is unusual and potentially disruptive.
- **SPF matching:** A TXT record is SPF if `value` starts with `v=spf1`. It's "null hard" if exactly `v=spf1 -all`, "null soft" if exactly `v=spf1 ~all`, otherwise "mail-enabled".
- **PURGE safety:** Only remove TXT records where value is exactly `v=spf1 -all`. Never remove mail-enabled SPF or other TXT records.
- **DMARC parsing:** Split on `;`, find `rua=`/`ruf=` tags, extract `mailto:` addresses. Handle multiple comma-separated addresses.
- **API errors:** Display error responses clearly. Do not retry automatically.

## Dependencies

- `requests` (CSC API calls + Cloudflare DoH lookups)
- No other external dependencies

## Out of Scope (future iterations)

- Automatic remediation of apex mail posture (null MX, null SPF, DMARC creation) — currently report-only for apex; DMARC creation is opt-in via flag
- Automatic creation of DMARC verification records on external (non-managed) domains — reported as manual action items
