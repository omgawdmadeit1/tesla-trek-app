# iOS signing (TestFlight)

`.github/workflows/testflight.yml` (push to `main`/`tr3k`, or manual) runs `fastlane beta`, which signs with ONE stored Apple Distribution certificate and uploads to TestFlight only (`skip_submission: true`; it never submits for review or changes the App Store version).

- Certificate: Apple Distribution: Joseph Taylor, ASC id `8LS5XMW7M7`, expires 2027-12-01. Shared with Echo Rhythm (`omgawdmadeit1/echo-rhythm`), same team `DQA38RTNF7`.
- The .p12 lives in repo secrets `DIST_CERT_P12_BASE64` / `DIST_CERT_PASSWORD` (source of truth on the Grok Bot box under `/home/box/.secrets/apple/echo-dist/`, chmod 600). Never commit it.
- The lane never creates or revokes certificates. Do not add `cert(generate_apple_certs: true)` or any revoke fallback back: on a shared team that revokes the other app's certificate.
- Profiles `tr3k-appstore`, `tr3k-liveactivity-appstore`, `tr3k-widget-appstore` are fetched with `force: false` and reused. Before sigh, the lane deletes only INVALID/EXPIRED profiles with those exact names so sigh can recreate the exact name once.
- Do not revoke `8LS5XMW7M7`, `S232T66DLS`, or `UFKXG624B6`.

## Rotating (before 2027-12-01, or if the cert is revoked)
1. `openssl genrsa -out dist.key 2048`; `openssl req -new -key dist.key -out dist.csr -subj "/CN=Joseph Taylor/C=US"`.
2. POST the CSR to the App Store Connect API `certificates` (type `DISTRIBUTION`). If at the limit, revoke only a certificate whose private key nobody holds.
3. Build a .p12 (`openssl pkcs12 -export -legacy ...`) with a random password; `gh secret set` both secrets (stdin, never echo) on BOTH echo-rhythm and tesla-trek-app.
4. The next run recreates the profiles automatically.
