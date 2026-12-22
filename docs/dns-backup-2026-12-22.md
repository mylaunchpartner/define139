# define139.com DNS — backup before the GHL cutover

Taken Dec 22, 2026 at 1:50 PM MST (UTC-07:00) from Squarespace Domains → define139.com → DNS
(nameservers ns-cloud-d1..d4.googledomains.com; account owner Greta).

## What changed in the cutover

Deleted preset **"Domain Connect to Entri"** (Webflow's connection). It held:

| Type  | Name           | TTL  | Data                  |
|-------|----------------|------|-----------------------|
| A     | @              | 1 hr | 198.202.211.1         |
| CNAME | k2._domainkey  | 1 hr | dkim2.mcsv.net        |
| CNAME | k3._domainkey  | 1 hr | dkim3.mcsv.net        |
| CNAME | www            | 1 hr | cdn.webflow.com       |

Added as custom records:

| Type  | Name           | Data                    |
|-------|----------------|-------------------------|
| A     | @              | 162.159.140.166 (GHL)   |
| CNAME | www            | sites.ludicrous.cloud (GHL) |
| CNAME | k2._domainkey  | dkim2.mcsv.net (Mailchimp, unchanged) |
| CNAME | k3._domainkey  | dkim3.mcsv.net (Mailchimp, unchanged) |

### To roll back to Webflow
In Squarespace DNS, edit the custom `@` A record back to `198.202.211.1` and the `www` CNAME back to
`cdn.webflow.com` (leave k2/k3 as they are). Webflow's site must still be published to define139.com.

## Records NOT touched

**Preset "Squarespace Domain Connect"**
| CNAME | _domainconnect | 1 hr | _domainconnect.domains.squarespace.com |

**Preset "Google Workspace"** (MX for Gmail): aspmx.l.google.com (1), alt1/alt2.aspmx.l.google.com (5), alt3/alt4.aspmx.l.google.com (10).

**Custom records**
| Type  | Name                 | TTL     | Data |
|-------|----------------------|---------|------|
| CNAME | complimentarysession | 30 mins | sites.ludicrous.cloud |
| CNAME | email.mail           | 1 hr    | mailgun.org |
| CNAME | gymtour              | 30 mins | sites.ludicrous.cloud |
| CNAME | join                 | 1 hr    | sites.ludicrous.cloud |
| MX    | mail                 | 1 hr    | mxa.mailgun.org |
| MX    | mail                 | 1 hr    | mxb.mailgun.org |
| TXT   | @                    | 4 hrs   | v=spf1 include:_spf.google.com ~all |
| TXT   | _dmarc               | 1 hr    | v=DMARC1; p=none; |
| TXT   | _dmarc.mail          | 4 hrs   | v=DMARC1;p=none; |
| TXT   | google._domainkey    | 30 mins | v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAqFWEQUrLQMq7JonbsLVGtq0NvKSzpnU2EFEV+v… (Google DKIM, full value in Squarespace) |
| TXT   | mail                 | 1 hr    | v=spf1 include:spf.leadconnectorhq.com include:mailgun.org ~all |
| TXT   | smtp._domainkey.mail | 1 hr    | k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCkEw42ilKz+33+BAdUyz6zmmvlxfPUL17S8J4VCvgV6L66E0B9t3q… (GHL/Mailgun DKIM, full value in Squarespace) |
