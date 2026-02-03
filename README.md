# secure-govt-email-audit

A compliance tool for managing null SPF records across DNS zones, auditing apex domain mail posture, and verifying DMARC external reporting configuration. Built to satisfy DIA's Secure Government Email framework requirements.

## Overview

When a domain isn't configured to send email, it should have:

- **Null SPF** (`v=spf1 -all`) — explicitly denies all mail senders
- **Null MX** (`0 .`) — indicates no mail server
- **DMARC with `p=reject`** — instructs receivers to reject spoofed mail

While DMARC `sp=reject` should make per-subdomain null SPF records redundant, the Secure Government Email framework requires explicit null SPF records on every subdomain. This tool automates that compliance requirement.

## Features

- **Subdomain SPF management** — automatically add `v=spf1 -all` to subdomains (A, AAAA, CNAME records) missing SPF
- **Orphan cleanup** — remove null SPF records from subdomains that no longer exist
- **Softfail remediation** — optionally harden `v=spf1 ~all` to `v=spf1 -all`
- **Apex mail audit** — report missing null MX, null SPF, or DMARC on non-mail domains
- **DMARC creation** — optionally add DMARC records using a configurable template
- **External reporting verification** — check that DMARC `rua`/`ruf` destinations have the required verification records on the destination domain
- **Dry-run summary** — review all proposed changes before applying
- **CSC Global Domain Manager API** — works with CSC's DNS management platform

## Quick Start

### Run in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jnimmo/secure-govt-email-audit/blob/master/spf_management.ipynb)

### Run in Jupyter

```bash
git clone https://github.com/jnimmo/secure-govt-email-audit.git
cd secure-mail-audit
pip install requests
jupyter notebook spf_management.ipynb
```

## Configuration

The notebook prompts for credentials at runtime (never stored in output):

- **API Key** — CSC Global Domain Manager API key
- **Bearer Token** — OAuth bearer token for authentication

Configurable options:

| Option                              | Default                     | Description                                  |
| ----------------------------------- | --------------------------- | -------------------------------------------- |
| `zone_names`                        | `["example.com"]`           | List of zones to process, or `["*"]` for all |
| `create_null_spf_records`           | `True`                      | Add/remove null SPF on subdomains            |
| `remediate_softfail_spf`            | `False`                     | Change `~all` to `-all`                      |
| `create_missing_dmarc`              | `False`                     | Add DMARC records using template             |
| `create_dmarc_verification_records` | `False`                     | Add verification records on managed zones    |
| `dmarc_template`                    | `"v=DMARC1; p=reject; ..."` | Template for new DMARC records               |
| `change_id`                         | `""`                        | Optional change ID for audit trail           |
| `edit_comments`                     | `""`                        | Optional comments on each edit               |

## Output

The dry-run summary shows:

1. **Subdomain stats table** — counts per zone (subdomains, mail-enabled SPF, null SPF, soft SPF, missing, actions)
2. **Apex mail status** — whether each zone's apex is mail-enabled or missing required records
3. **DMARC verification** — status of external reporting verification records (managed and external domains)
4. **Active flags** — which actions are enabled
5. **Total edits** — count of changes to be submitted

## Requirements

- Python 3.8+
- `requests` library
- CSC Global Domain Manager API access

## License

MIT
