# Shopar Android SDK Guidelines

- Keep the Agency and Discovery Gradle products independently consumable.
- Never add feature flags, default-disabled activation, staged rollout switches, or a global kill switch.
- Use the public, allowlisted protocol bindings checked into this repository; builds must not fetch private Shopar repositories or credentials.
- Agency sessions use only the capability-limited Agency contract. Discovery requests never attach a PWT, even if both products are installed in one host app.
- Use standard Android app-private storage/OS protections. Do not add SDK-managed encryption or token wrapping.
- Never return PWTs/refresh tokens through public APIs/callbacks or write credentials to logs, analytics, crash reports, or deep links.
- Keep `app_id`, `placement_id`, session source, link source, and financial owner as distinct values.
- Do not expose raw affiliate targets in catalog, placement, or SDK callbacks; use Shopar redirect handoff.
- Do not collect advertising IDs, hardware serials, MAC addresses, or fingerprinting data.
- Raster assets use WebP where supported. Keep the public checkout buildable without internal credentials.

## Shopar Google Search Console access

- Use the shared Shopar service-account JSON at `../shopar-infra/secrets/firebase/firebase-adminsdk.json`; from `shopar-infra`, the path is `secrets/firebase/firebase-adminsdk.json`. Its identity is `firebase-adminsdk-fbsvc@shopar-app.iam.gserviceaccount.com`.
- The user authorized this service account on the Shopar Search Console property with Full permission (2026-12-10). Use the read-only OAuth scope `https://www.googleapis.com/auth/webmasters.readonly` for Search Console analysis.
- `searchconsole.googleapis.com` is enabled in the credential's Google Cloud project `shopar-app` (project number `490535776574`). On 2026-12-11, a read-only `sites.list` request succeeded and returned `sc-domain:shopar.app` with `siteFullUser`. If a future request returns `403 SERVICE_DISABLED`, verify that this API remains enabled in that project.
- This is the existing Firebase Admin credential, not a Search Console-only key. Keep its existing secret-file protections: never copy it into another repo, commit it, print its contents/private key, place it in logs, or send it to third parties. Do not rotate, replace, or broaden its Google Cloud IAM grants as part of Search Console work.
- Do not treat public search results or a successful Search Console property grant as API access confirmation; verify API availability with a read-only Search Console request before reporting data.
