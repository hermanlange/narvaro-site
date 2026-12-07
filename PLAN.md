# narvaro.app: Framer → GitHub Pages

Repo: `hermanlange/narvaro-site`, Pages from `main` / root, custom domain `www.narvaro.app` (file `CNAME`).
The App Store listing links to https://www.narvaro.app/privacy, served by `privacy/index.html`.

## DNS change at GoDaddy (narvaro.app → DNS → Manage)

Keep, do not touch (Microsoft 365 mail):
- MX `@` → `narvaro-app.mail.protection.outlook.com`
- CNAME `autodiscover` → `autodiscover.outlook.com`
- TXT `@` `NETORG20395513.onmicrosoft.com`
- TXT `@` `v=spf1 …` (and any other TXT records)

Remove (Framer):
- A `@` → `31.43.160.6`
- A `@` → `31.43.161.6`
- CNAME `www` → `sites.framer.app`

Add (GitHub Pages):
- A `@` → `185.199.108.153`
- A `@` → `185.199.109.153`
- A `@` → `185.199.110.153`
- A `@` → `185.199.111.153`
- CNAME `www` → `hermanlange.github.io`

TTL: default (1 hour) is fine.

## After DNS

1. GitHub → repo → Settings → Pages shows "DNS check successful".
2. Wait for the certificate (up to an hour), then tick **Enforce HTTPS**.
3. Check https://www.narvaro.app/, https://narvaro.app/ (redirects to www), https://www.narvaro.app/privacy.

## Rollback

Put the three Framer records back and remove the GitHub ones.
