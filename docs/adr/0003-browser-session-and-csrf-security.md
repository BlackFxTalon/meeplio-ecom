# Use short-lived access JWTs with rotating server-side sessions

Meeplio Store authenticates browser requests with a 10-minute RS256 access JWT in an HttpOnly cookie and a stateful opaque refresh credential backed by a server-side Session token family. Refresh credentials rotate on every use, are stored only as hashes, and revoke the Session when an already-used token is presented; browser mutations additionally require signed double-submit CSRF protection and same-origin request checks.

## Considered options

- A refresh JWT was rejected because server-side revocation and reuse detection are required; an opaque credential keeps the refresh mechanism honest about being stateful.
- Browser storage was rejected because bearer credentials must not be readable by JavaScript; production credentials use Secure, HttpOnly, SameSite cookies.
- Refreshing during Next.js SSR was rejected because concurrent renders can race rotating credentials; personalized routes use a browser-side single-flight refresh wrapper while NestJS remains the authorization gate.
- SameSite alone was rejected as the only CSRF defense; unsafe requests also require a signed token, an allowed Origin/Referer, and non-cross-site Fetch Metadata.
- Permanent account lockout was rejected because it enables denial of service; bounded rate limits and temporary backoff are used instead.

## Consequences

The data model includes a Session token family and child `SessionRefreshToken` hashes with consumed/revoked state. Sensitive operations check the Session in PostgreSQL, admin operations also reload current roles, and ownership always comes from canonical rows. Deployment must provide RS256 and CSRF key sets with controlled rotation, a trusted reverse-proxy boundary, HTTPS/security headers, and secret-safe logging; tests must cover cookie flags, CSRF, refresh races/reuse, revocation, authorization, rate limits, and open redirects.
