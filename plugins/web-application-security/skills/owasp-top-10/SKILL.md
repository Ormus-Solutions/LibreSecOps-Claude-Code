---
name: "owasp-top-10"
description: "Knowledge base for all ten OWASP Top 10:2025 categories with vulnerable and fixed code examples, a 2021-to-2025 mapping table, detection techniques, universal defense patterns, and framework security checklists. Use when reviewing web code for a specific vulnerability class or explaining an OWASP category and its fix."
---

# OWASP Top 10:2025

> Comprehensive knowledge base covering all ten OWASP categories with vulnerability patterns, detection techniques, code examples, and framework-specific mitigations.

## Knowledge Base

### 2021 to 2025 Mapping

The 2025 edition has two new categories and one consolidation. Use this table to translate findings, reports and tool output that still carry 2021 numbers.

| 2021 | 2025 | Change |
|------|------|--------|
| A01:2021 Broken Access Control | A01:2025 Broken Access Control | Stays #1. SSRF is rolled into it. |
| A02:2021 Cryptographic Failures | A04:2025 Cryptographic Failures | Falls from #2 to #4. |
| A03:2021 Injection | A05:2025 Injection | Falls from #3 to #5. |
| A04:2021 Insecure Design | A06:2025 Insecure Design | Falls from #4 to #6. |
| A05:2021 Security Misconfiguration | A02:2025 Security Misconfiguration | Moves up from #5 to #2. |
| A06:2021 Vulnerable and Outdated Components | A03:2025 Software Supply Chain Failures | Expanded to dependencies, build systems and distribution infrastructure. |
| A07:2021 Identification and Authentication Failures | A07:2025 Authentication Failures | Stays #7. Renamed. |
| A08:2021 Software and Data Integrity Failures | A08:2025 Software or Data Integrity Failures | Stays #8. Renamed. |
| A09:2021 Security Logging and Monitoring Failures | A09:2025 Security Logging and Alerting Failures | Stays #9. Renamed to stress alerting. |
| A10:2021 Server-Side Request Forgery (SSRF) | A01:2025 Broken Access Control | Rolled into A01. |
| (none) | A10:2025 Mishandling of Exceptional Conditions | New in 2025. |

### A01:2025 - Broken Access Control

Holds #1 in the 2025 edition, and Server-Side Request Forgery (SSRF) is now part of it. This category covers failures in enforcing that users cannot act outside their intended permissions.

**Vulnerability Patterns**:
- **IDOR (Insecure Direct Object Reference)**: Accessing resources by manipulating identifiers. `GET /api/users/1234/profile` where changing `1234` to `1235` returns another user's data without ownership check.
- **Missing function-level access control**: Admin endpoints accessible to regular users. No middleware/decorator enforcing role checks on sensitive routes.
- **Path traversal**: `GET /files?name=../../../etc/passwd` -- file operations using user-supplied paths without canonicalization and validation.
- **CORS misconfiguration**: `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`, or reflecting the `Origin` header without validation.
- **JWT manipulation**: Changing `alg` to `none`, substituting HMAC for RSA keys, modifying claims without signature verification.
- **Forced browsing**: Accessing admin pages, backup files, or API documentation that isn't linked but exists on the server.

**Detection in Code**:
```python
# VULNERABLE: No ownership check
@app.route('/api/orders/<order_id>')
def get_order(order_id):
    return Order.query.get(order_id).to_json()

# FIXED: Verify the order belongs to the current user
@app.route('/api/orders/<order_id>')
@login_required
def get_order(order_id):
    order = Order.query.get_or_404(order_id)
    if order.user_id != current_user.id:
        abort(403)
    return order.to_json()
```

**Server-Side Request Forgery (SSRF)**: Its own category in 2021, rolled into Broken Access Control in 2025. Occurs when a web application fetches a remote resource without validating the user-supplied URL.

**SSRF Patterns**:
- **Direct SSRF**: `GET /api/fetch?url=http://169.254.169.254/latest/meta-data/` -- accessing cloud metadata endpoints through the application
- **Blind SSRF**: Application makes the request but doesn't return the response. Detected via out-of-band techniques (DNS lookups, time delays)
- **SSRF via URL parsers**: Exploiting parser inconsistencies (`http://evil.com#@expected.com`, `http://127.0.0.1:80\@expected.com`, URL with Unicode characters)
- **DNS rebinding**: URL validation passes against a legitimate domain, but DNS re-resolves to an internal IP between validation and request
- **Protocol smuggling**: Using non-HTTP protocols via SSRF (`gopher://`, `file://`, `dict://`) to interact with internal services

**SSRF Detection in Code**:
```python
# VULNERABLE: Unvalidated URL fetch
@app.route('/preview')
def preview():
    url = request.args.get('url')
    response = requests.get(url)
    return response.text

# FIXED: URL validation with allowlist
@app.route('/preview')
def preview():
    url = request.args.get('url')
    parsed = urlparse(url)
    if parsed.scheme not in ('http', 'https'):
        abort(400)
    if not is_allowed_host(parsed.hostname):
        abort(403)
    # Also: resolve DNS and check against internal ranges before fetching
    ip = socket.getaddrinfo(parsed.hostname, None)[0][4][0]
    if ipaddress.ip_address(ip).is_private:
        abort(403)
    response = requests.get(url, allow_redirects=False)
    return response.text
```

### A02:2025 - Security Misconfiguration

Moved up from #5 in 2021 to #2. Often a result of insecure default configurations, incomplete configurations, or ad hoc configurations.

**Vulnerability Patterns**:
- **Debug mode in production**: `DEBUG=True` in Django, `FLASK_DEBUG=1`, Spring Boot Actuator endpoints exposed, Node.js `--inspect` flag
- **Default credentials**: Database servers, admin panels, API management consoles, message brokers left with factory defaults
- **Unnecessary services**: Open ports, enabled but unused features, sample applications deployed to production
- **Missing security headers**: No `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`
- **Permissive cloud IAM**: S3 buckets with public access, overly broad IAM roles, missing resource policies
- **Verbose error messages**: Stack traces, SQL errors, internal paths exposed to end users

**Detection in Code**:
```python
# VULNERABLE: Django settings.py
DEBUG = True
ALLOWED_HOSTS = ['*']
SECRET_KEY = 'django-insecure-abc123'

# FIXED:
DEBUG = False
ALLOWED_HOSTS = ['myapp.example.com']
SECRET_KEY = os.environ['DJANGO_SECRET_KEY']
```

### A03:2025 - Software Supply Chain Failures

Expands the 2021 category Vulnerable and Outdated Components to compromises anywhere in the ecosystem of software dependencies, build systems, and distribution infrastructure. The challenge is knowing what you use, where it comes from, and whether it is vulnerable.

**Vulnerability Patterns**:
- **Outdated dependencies**: Not updating packages with known CVEs. Using `lodash` < 4.17.21 (prototype pollution), `log4j` < 2.17.1 (RCE), `jackson-databind` with polymorphic deserialization
- **Unmaintained packages**: Dependencies with no updates for 2+ years, archived repositories, single-maintainer projects
- **Transitive dependencies**: Vulnerable packages pulled in as dependencies of dependencies. Not visible in top-level manifest but present in lock files.
- **Missing lock files**: `package-lock.json`, `yarn.lock`, `Pipfile.lock`, `Gemfile.lock` not committed, allowing version drift
- **Floating versions**: `*`, `latest` or wide ranges in a manifest, and builds that resolve versions at install time (`npm install`, `pip install` without pins) instead of installing what the lock file records
- **Untrusted sources**: Dependencies fetched from a URL, a git branch or a registry over plain HTTP; a registry or index override in `.npmrc` or `pip.conf` that points away from the official source
- **Install-time code execution**: Package lifecycle scripts (`preinstall`, `postinstall`) run during the build with access to tokens and secrets in the environment
- **Unused and unneeded components**: Dependencies, features and files that nothing imports still ship and still widen the attack surface
- **No inventory**: No Software Bill of Materials (SBOM) and no automated scan of the dependency tree in the build, so a new advisory for a component in use goes unnoticed
- **Weak pipeline**: A CI/CD pipeline with broader access than the systems it deploys: secrets shared across environments, secrets committed to the repository, unprotected branches, one person able to push code to production without a second reviewer

**Detection in Code**:
```bash
# VULNERABLE: resolves version ranges at build time and runs package lifecycle scripts
npm install

# FIXED: installs exactly what the committed lock file records, without lifecycle scripts
npm ci --ignore-scripts
```

**Fix Guidance**:
- Pin exact versions, commit the lock file, and make the build fail when the manifest and the lock file disagree
- Take components only from official sources over secure links, and prefer signed packages
- Generate an SBOM for each build and scan it against CVE, NVD and OSV data (OWASP Dependency-Track, OWASP Dependency-Check, retire.js)
- Remove unused dependencies; replace components that no longer receive security patches
- Harden the repository and the pipeline: protected branches, MFA, environment-scoped secrets, signed builds, promote one built artifact through the environments instead of rebuilding
- Roll updates out in stages so a compromised upstream release does not reach every system at once

### A04:2025 - Cryptographic Failures

Fell from #2 to #4. Focuses on failures related to cryptography that lead to exposure of sensitive data.

**Vulnerability Patterns**:
- **Cleartext transmission**: HTTP for login pages, API tokens in URL parameters, sensitive data in unencrypted WebSocket connections
- **Weak hashing**: MD5 or SHA-1 for passwords. Using hashing without salt. Using fast hashes instead of bcrypt/scrypt/argon2id.
- **Hardcoded secrets**: API keys, database passwords, JWT signing keys committed to source code or configuration files
- **Weak random number generation**: Using `Math.random()`, `random.random()`, or `rand()` for security-sensitive values (tokens, nonces, keys)
- **Insufficient key length**: RSA < 2048 bits, AES < 128 bits, ECDSA < 256 bits
- **ECB mode**: Using AES-ECB which preserves plaintext patterns
- **Missing certificate validation**: `verify=False` in HTTP clients, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `rejectUnauthorized: false`

**Detection in Code**:
```javascript
// VULNERABLE: Weak password hashing
const hash = crypto.createHash('md5').update(password).digest('hex');

// FIXED: Use bcrypt with appropriate cost factor
const hash = await bcrypt.hash(password, 12);
```

### A05:2025 - Injection

Fell from #3 to #5. Injection flaws occur when untrusted data is sent to an interpreter as part of a command or query.

**Vulnerability Patterns**:
- **SQL Injection**: String concatenation in SQL queries. Format strings with user input. Stored procedures called with unparameterized input.
- **NoSQL Injection**: MongoDB `$where`, `$gt`, `$ne` operators from parsed JSON input. `{"username": {"$ne": ""}, "password": {"$ne": ""}}` bypasses authentication.
- **OS Command Injection**: `os.system('ping ' + user_input)`, `exec('nslookup ' + domain)`, backtick interpolation with user data.
- **SSTI (Server-Side Template Injection)**: User input rendered as template code. Jinja2: `{{7*7}}` produces `49`. Freemarker: `<#assign ex="freemarker.template.utility.Execute"?new()>${ex("id")}`.
- **LDAP Injection**: `(&(uid=` + username + `)(password=` + password + `))` allows `*)(uid=*))(|(uid=*` to bypass authentication.
- **XPath Injection**: Similar to SQL injection but against XML data stores.

**Detection in Code**:
```python
# VULNERABLE: SQL injection via string formatting
cursor.execute(f"SELECT * FROM users WHERE username = '{username}'")

# FIXED: Parameterized query
cursor.execute("SELECT * FROM users WHERE username = %s", (username,))
```

### A06:2025 - Insecure Design

Introduced in 2021, now #6 (from #4). Focuses on risks related to design and architectural flaws. Cannot be fixed by perfect implementation -- the design itself is flawed.

**Vulnerability Patterns**:
- **Missing rate limiting**: No throttling on login, registration, password reset, or OTP verification allows brute force attacks
- **Unlimited resource consumption**: File upload without size limits, API endpoints returning unbounded result sets, recursive operations without depth limits
- **Missing fraud controls**: No velocity checks on financial transactions, no anomaly detection on account changes
- **Insecure password recovery**: Security questions with guessable answers, password reset links that don't expire, reset tokens sent to unverified email
- **Trust boundary confusion**: Client-side validation relied upon without server-side enforcement. Mobile app business logic enforced only in the client.

### A07:2025 - Authentication Failures

Holds #7. The 2021 name was "Identification and Authentication Failures." Covers failures in confirming user identity, authentication, and session management.

**Vulnerability Patterns**:
- **Credential stuffing susceptibility**: No rate limiting, no account lockout, no CAPTCHA, no breach password checking
- **Weak password policy**: Allowing common passwords, no minimum length, no complexity requirements (or overly rigid ones that drive users to patterns)
- **Session fixation**: Session ID not rotated after authentication. Attacker sets session ID via URL parameter or cookie before victim authenticates.
- **Session token in URL**: `jsessionid` in URL, token in query parameters -- leaks via Referer header, browser history, logs
- **Missing session invalidation**: Logout doesn't destroy server-side session. Password change doesn't invalidate existing sessions.
- **Predictable tokens**: Sequential session IDs, timestamps as tokens, insufficient entropy in random generation

**Detection in Code**:
```javascript
// VULNERABLE: Session not rotated after login
app.post('/login', (req, res) => {
  if (validCredentials(req.body)) {
    req.session.user = req.body.username;  // Same session ID
    res.redirect('/dashboard');
  }
});

// FIXED: Regenerate session after authentication
app.post('/login', (req, res) => {
  if (validCredentials(req.body)) {
    req.session.regenerate((err) => {
      req.session.user = req.body.username;
      res.redirect('/dashboard');
    });
  }
});
```

### A08:2025 - Software or Data Integrity Failures

Holds #8. The 2021 name was "Software and Data Integrity Failures." Focuses on assumptions about software updates, critical data, and CI/CD pipelines without verifying integrity. A03:2025 covers the wider dependency and build ecosystem; this category covers the trust boundaries and integrity checks of the application's own code and data.

**Vulnerability Patterns**:
- **Insecure deserialization**: `pickle.loads(user_data)` in Python, `unserialize()` in PHP, Java `ObjectInputStream` from untrusted sources, YAML `load()` vs `safe_load()`
- **Unsigned updates**: Auto-update mechanisms that don't verify code signatures. Package managers without integrity checking.
- **CI/CD pipeline poisoning**: Pull request workflows that execute untrusted code, secrets exposed in build logs, compromised build dependencies
- **Missing Subresource Integrity (SRI)**: Loading JavaScript from CDNs without `integrity` attributes

### A09:2025 - Security Logging and Alerting Failures

Holds #9. The 2021 name was "Security Logging and Monitoring Failures"; the new name stresses alerting, because logging with no alerting does little to identify an incident. Covers insufficient logging, detection, monitoring, alerting, and active response. Without logging, breaches cannot be detected.

**Vulnerability Patterns**:
- **Missing audit events**: No logging of login attempts (success/failure), access control decisions, input validation failures, application errors
- **Log injection**: User input written to logs without sanitization. Attacker injects fake log entries or CRLF sequences.
- **Sensitive data in logs**: Passwords, tokens, credit card numbers, PII written to log files
- **No alerting**: Logs exist but nobody monitors them. No automated alerts for suspicious patterns.
- **Insufficient retention**: Logs deleted before forensic investigation can use them

### A10:2025 - Mishandling of Exceptional Conditions

New in 2025. Covers improper error handling, logical errors, failing open, and other failures that stem from abnormal conditions: the application does not prevent an unusual situation, does not detect it, or responds to it poorly.

**Vulnerability Patterns**:
- **Failing open**: An error in an authorization, authentication or validation step lets the request continue. `except Exception: return True`, a `catch` block that falls through to the protected action, a default branch that grants access.
- **Swallowed errors**: Empty `catch` or `except: pass` blocks, errors detected and then ignored, so the program continues in an unknown state
- **Generic catch at the top only**: One broad `catch (Exception e)` far from where the error happens, instead of handling at the call that fails plus a global handler as the last net
- **Unchecked return values**: Ignoring the result of a call that signals failure by return value or status code (a write, a permission drop, a signature check, an HTTP call to another service)
- **Missing or extra parameters**: Handlers that assume a parameter exists and dereference `null`/`None`, or that accept duplicate and unexpected parameters without rejecting the request
- **Partial transactions**: A multi-step operation (debit, credit, record) that stops halfway on an error and does not roll back every step
- **Resources not released on error**: File handles, locks, connections or temporary files left open on the exception path, so repeated errors exhaust the resource
- **Errors that leak internals**: Stack traces, SQL errors, internal paths or debug output returned to the user; each forced error tells the attacker more about the system
- **Missing default case**: A `switch` or `if/elif` chain over roles, states or message types with no default branch that rejects the unknown value

**Detection in Code**:
```python
# VULNERABLE: an error in the permission check grants access, and the transfer can stop halfway
def transfer(user, src, dst, amount):
    try:
        allowed = permissions.can_debit(user, src)
    except Exception:
        allowed = True  # fails open
    if allowed:
        src.debit(amount)
        dst.credit(amount)  # an error here leaves the debit in place

# FIXED: deny on error, and roll back the whole transaction on any failure
def transfer(user, src, dst, amount):
    try:
        allowed = permissions.can_debit(user, src)
    except PermissionServiceError:
        logger.exception("permission check failed for account %s", src.id)
        allowed = False  # fails closed
    if not allowed:
        abort(403)
    with db.transaction():  # commits only if every step succeeds
        src.debit(amount)
        dst.credit(amount)
```

**Fix Guidance**:
- Handle each error where it occurs, and keep one global exception handler for anything that was missed
- Fail closed: on an error, deny the action and roll back every part of a transaction instead of trying to resume it halfway
- Return a generic error to the user; write the detail to the log and raise an alert when the pattern warrants it (see A09:2025)
- Release resources on every path (`finally`, `with`, try-with-resources, `defer`)
- Validate input strictly, and put rate limits, quotas and size limits on every operation so that abnormal conditions are rarer
- Handle exceptional conditions the same way across the application, in one place, so the control can be reviewed

## Patterns

### Universal Defense Patterns

1. **Input validation**: Validate all input against expected format, length, type, and range. Use allowlists over denylists.
2. **Output encoding**: Encode output based on the context (HTML, JS, URL, CSS, SQL). Never assume one encoding works for all contexts.
3. **Parameterized queries**: Use prepared statements or ORM query builders for all database interaction. Never concatenate user input into queries.
4. **Principle of least privilege**: Every component operates with minimum required permissions. Database accounts, API keys, file system access.
5. **Defense in depth**: Layer security controls. Don't rely on a single point of enforcement.
6. **Fail secure**: Errors should deny access, not grant it. `if (!authorized) deny` is safer than `if (authorized) allow`.
7. **Security by default**: Secure configuration should be the default. Developers should have to opt out of security, not opt in.

### Framework Security Checklists

**Node.js/Express**: `helmet` for headers, `express-rate-limit`, `csurf` or token-based CSRF, `express-validator`, `hpp` for HTTP parameter pollution, disable `x-powered-by`.

**Python/Django**: `SECURE_SSL_REDIRECT`, `CSRF_COOKIE_HTTPONLY`, `SESSION_COOKIE_SECURE`, `SECURE_HSTS_SECONDS`, `SECURE_CONTENT_TYPE_NOSNIFF`, run `python manage.py check --deploy`.

**Ruby on Rails**: `config.force_ssl`, `protect_from_forgery`, `config.filter_parameters`, strong parameters, `config.action_dispatch.default_headers`.

**Java/Spring**: Spring Security configuration (CSRF, CORS, headers, session management), `@PreAuthorize` annotations, `@Validated` on controllers.

## Anti-Patterns

- **Denylisting dangerous input**: Trying to filter specific attack strings (`<script>`, `DROP TABLE`). Attackers have unlimited bypass variations. Use allowlisting and parameterization instead.
- **Client-side-only validation**: All client-side checks must be replicated server-side. The client is in the attacker's control.
- **Security through obscurity**: Unlinked admin pages, non-standard ports, custom encoding. These delay attackers by minutes, not prevent them.
- **Rolling your own crypto**: Custom encryption, hashing, or token generation. Use established libraries (libsodium, bcrypt, platform-native secure random).
- **Encoding for the wrong context**: Using HTML encoding in a JavaScript context, or URL encoding in an HTML attribute. Each context needs its specific encoder.
- **Catching and swallowing exceptions**: `catch (e) {}` hides errors that could indicate attacks. Log security-relevant exceptions with context.
- **Trusting internal network**: Internal services should still authenticate and authorize. Zero trust applies behind the firewall too.

## References

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [CWE/SANS Top 25 Most Dangerous Software Weaknesses](https://cwe.mitre.org/top25/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [NIST SP 800-53 Security Controls](https://csf.tools/reference/nist-sp-800-53/)
