[← NestJS](07-nestjs.md) · [← Roadmap index](README.md) · [SQL, PostgreSQL & Prisma →](09-sql-postgresql-prisma.md)

# 8. Authentication & Security

*Phase 2 · Backend Core · Topic 8 of 23  ·  **Priority:** High*

> **About:** Your resume says JWT, OAuth 2.0, AES-encrypted tokens and prompt-injection defense. They will test whether you understand them, not just used them.  
> **Focus:** Session vs JWT · Access and refresh tokens · OAuth 2.0 flow · Password hashing, AES · OWASP Top 10, multi-tenant isolation

### 8.1 Authentication vs authorization?

Authentication is proving who you are, like logging in. Authorization is deciding what you're allowed to do, like only admins can delete users. Authentication comes first.

### 8.2 What is a JWT and what's inside it?

A JSON Web Token has three base64url parts: header (algorithm), payload (claims like user ID, role, expiry) and signature. The server verifies the signature with its secret or public key, so it trusts the payload without a database lookup. The payload is only encoded, not encrypted, so never put secrets in it.

### 8.3 Session-based vs JWT authentication?

Sessions store state on the server and send a session ID cookie; easy to revoke but needs shared storage across servers. JWTs are stateless and scale easily, but they're hard to revoke before expiry. A common middle ground is short-lived access tokens with refresh tokens.

### 8.4 How do access and refresh tokens work?

The access token is short-lived, like 15 minutes, and sent on every request. The refresh token is long-lived, stored securely, and only used to get new access tokens. If an access token leaks, damage is limited. Rotating refresh tokens and storing them hashed lets you revoke sessions.

### 8.5 How do you log out a user with JWTs?

Delete or revoke the refresh token on the server, and let the short access token expire. For instant revocation, keep a denylist of token IDs in Redis until their expiry, or a token version on the user that you check.

### 8.6 Where should a web app store tokens?

An httpOnly, Secure, SameSite cookie is safest against XSS, since JavaScript can't read it, but you need CSRF protection. localStorage is easy but any XSS can steal the token. For mobile apps like our React Native app, use secure storage such as Keychain or Keystore.

### 8.7 Explain the OAuth 2.0 authorization code flow.

The user is redirected to the provider (like Meta or Google) and approves access. The provider redirects back with a short-lived code. My backend exchanges that code, plus a client secret, for an access token and usually a refresh token. Then my backend calls the provider's API with the token. PKCE adds protection for public clients.

### 8.8 How did you handle OAuth tokens in ReportPilot?

After the OAuth exchange, I encrypted the access and refresh tokens with AES before storing them in PostgreSQL, with the key coming from the environment, not the database. So a database leak alone doesn't expose users' Meta or Google accounts. Tokens were refreshed before expiry for scheduled imports.

### 8.9 OAuth vs OpenID Connect?

OAuth 2.0 is for authorization: giving an app access to an API on your behalf. OpenID Connect adds authentication on top, with an ID token that says who the user is. 'Login with Google' uses OIDC.

### 8.10 How should passwords be stored?

Hash them with a slow, salted algorithm like bcrypt or argon2. Salt makes identical passwords hash differently and stops rainbow tables. Never store plain text, and never use fast hashes like MD5 or SHA-256 alone for passwords.

### 8.11 What is AES and what mode would you use?

AES is a symmetric block cipher. Use an authenticated mode like AES-256-GCM, which gives both confidentiality and tamper detection. Each encryption needs a unique random IV, stored next to the ciphertext. Keep the key outside the database.

### 8.12 What is SQL injection and how do you prevent it?

An attacker puts SQL in input that gets concatenated into a query. Prevent it with parameterized queries; ORMs like Prisma do this by default. Be careful with raw queries, and validate inputs.

### 8.13 What is XSS?

Cross-site scripting is when attacker-controlled script runs in another user's browser, usually through unescaped user content. Prevent it by escaping output (React does this by default), avoiding dangerouslySetInnerHTML, using a Content Security Policy and httpOnly cookies.

### 8.14 What is CSRF?

Cross-site request forgery tricks a logged-in user's browser into sending a request to your site with their cookies. Defend with SameSite cookies, CSRF tokens, and not using cookies for auth on APIs that use bearer tokens.

### 8.15 Name items from the OWASP Top 10.

Broken access control (number one), cryptographic failures, injection, insecure design, security misconfiguration, vulnerable components, authentication failures, data integrity failures, logging and monitoring failures, and SSRF.

### 8.16 How do you prevent one tenant from seeing another tenant's data?

Take the tenant ID only from the verified token, never from the request body. Scope every query by it, ideally enforced in one place. Add tests that try cross-tenant access. For RAG, I applied the same rule to retrieval, so the vector search only returns chunks from the user's institution.

### 8.17 What is role-based access control?

Users get roles like student, placement officer and admin, and each role has permissions. In NestJS, a @Roles decorator marks routes and a RolesGuard checks the user's role. For finer rules, like 'only edit your own profile', you add ownership checks in the service.

### 8.18 How do you protect against brute-force login attempts?

Rate limit login by IP and by account, add increasing delays or temporary lockouts, use generic error messages so attackers can't tell which usernames exist, and alert on unusual patterns.

### 8.19 How do you manage secrets?

Keep them in environment variables or a secrets manager, never in git. Use GitHub Actions secrets in CI. Rotate keys periodically and give each service only the permissions it needs.

### 8.20 What is SSRF and why does it matter for AI apps?

Server-side request forgery is when an attacker makes your server fetch a URL they choose, like internal metadata endpoints. It matters for AI agents that can call tools or fetch URLs, because a prompt injection could trigger that. Defend with allowlists of hosts and blocking internal IP ranges.

---

[← NestJS](07-nestjs.md) · [← Roadmap index](README.md) · [SQL, PostgreSQL & Prisma →](09-sql-postgresql-prisma.md)
