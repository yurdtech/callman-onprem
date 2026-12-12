# Login methods (local and LDAP / Active Directory)

Callman supports two ways to sign in:

- **Email and password** — Callman's built-in accounts. On by default.
- **LDAP / Active Directory** — staff sign in with their existing corporate
  credentials.

Both are configured in the **admin panel**, not in `.env`. Open
`http://<this-host>:5100` (or your `CALLMAN_ADMIN_PORT`), log in, and go to
**On-Prem → Authentication**.

Changes apply within about 30 seconds. **No `.env` edit, no restart, and no
shell access to the server** — including for the CA certificate, which you
paste into the form.

> **The desktop application is the same binary for everyone.** You do not
> rebuild or reconfigure it. It asks the backend which methods are enabled
> and shows the right login screen automatically.

> Everything works **air-gapped** — Callman talks to *your* directory server,
> never to the internet.

> **The admin panel keeps its own local login** (`ADMIN_BOOTSTRAP_EMAIL` /
> `ADMIN_BOOTSTRAP_PASSWORD`, plus any admin you gave a password). Local
> passwords never depend on this screen, so even a completely broken
> directory configuration can always be fixed from the panel — you cannot lock
> yourself out of the fix. The panel *can additionally* sign admins in through
> the LDAP connection configured here — see
> [section 8](#8-signing-in-to-the-admin-panel-with-ldap).

---

## 1. Email and password

| Setting | What it does |
|---|---|
| **Allow email and password login** | Callman's built-in login. Keep it on unless every single user comes from your directory. |
| **Let people create their own account** | When off, the desktop hides **Register** *and* the server refuses new signups. Turn this off on a directory-backed deployment so accounts can only come from LDAP. |

> Turning registration off is enforced by the server, not just hidden in the
> app. That matters: with it on, anyone who can reach the API can create a
> local account that bypasses your directory.

---

## 2. LDAP / Active Directory

### Create a read-only service account

Callman binds to your directory with a dedicated **service account** to look
users up. It needs only **read** access to the user subtree — never admin
rights.

1. Create a normal user in your directory, e.g.
   `cn=callman-svc,ou=services,dc=acme,dc=local`, with a strong,
   non-expiring password.
2. Grant it read access to the attributes Callman reads: the uid attribute,
   `mail`, and the display-name attribute, for entries under your user base.

The service-account password is stored **encrypted** in the database and is
never shown again — the screen displays only its last four characters.

### Fill in the form

| Field | Example | Notes |
|---|---|---|
| **Server URL** | `ldaps://ldap.acme.local:636` | LDAPS recommended. For `ldap://…:389`, enable **Use StartTLS**. |
| **Service account DN** | `cn=callman-svc,ou=services,dc=acme,dc=local` | The account above. |
| **Service account password** | — | Leave empty when editing to keep the stored one. |
| **Base DN** | `ou=users,dc=acme,dc=local` | Where to search for users. |
| **User filter** | `(sAMAccountName={{username}})` | **Must contain `{{username}}`** — see below. |
| **Unique id attribute** | AD: `objectGUID` · OpenLDAP: `entryUUID` | A **stable** id, so the link survives a rename or an OU move. Do not use the DN. |
| **Email attribute** | `mail` | Becomes the Callman account email. |
| **Display name attribute** | AD: `displayName` · OpenLDAP: `cn` | — |

### The user filter

`{{username}}` is replaced with whatever the user typed, safely escaped —
LDAP injection is not possible.

| Directory | Filter | Users log in with |
|---|---|---|
| Active Directory | `(sAMAccountName={{username}})` | their AD username (`jdoe`) |
| AD, by email | `(userPrincipalName={{username}})` | their UPN / email |
| OpenLDAP | `(uid={{username}})` | their uid |
| Either, by email | `(mail={{username}})` | their email address |

The filter must match **exactly one** entry. If it matches zero or several,
the login is rejected — Callman never guesses. **Test connection** tells you
how many entries matched.

### TLS

LDAP carries passwords, so Callman requires an encrypted connection:

- **LDAPS (recommended)** — a `ldaps://host:636` URL.
- **StartTLS** — an `ldap://host:389` URL plus **Use StartTLS**.

If your directory uses a **private or internal CA** (common with Active
Directory), paste the CA certificate into the **CA certificate** box. Export
it as PEM and paste the whole thing, including the
`-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines. Nothing
needs to be copied onto the server.

> **Escape hatch (discouraged):** *Allow an unencrypted connection* permits
> plain `ldap://` with no TLS. Passwords then cross the network in cleartext.
> Use only on an isolated lab network; the backend logs a loud warning.

### Test before you save

Press **Test connection**. It performs the same steps as a real login:

1. Connects and signs in as the service account.
2. If you supplied a **directory username**, searches with your actual filter
   and reports the entry it found — DN, email, display name, unique id.
3. If you also supplied **that user's password**, binds as them, which proves
   end-to-end that logins will work.

Nothing is saved by the test. **Enabling LDAP requires a passing test**, and
editing any field afterwards means you must test again — that guard is what
stops a mistyped setting from locking your users out.

---

## 3. Which method is tried first

With both methods on, choose the order. **Directory first** means corporate
users authenticate against LDAP while local admin or service accounts still
work as a fallback — useful if the directory becomes unreachable.

Keep at least one local account working as a break-glass login.

---

## 4. "Forgot password?" link

Point it at your internal or AD self-service reset page and the desktop login
screen shows a **Forgot password?** link. Leave it empty and the link is
hidden.

---

## 5. How an LDAP login works

1. User enters their username (or email) and password in the desktop app.
2. Callman binds as the service account and searches with your filter.
3. Callman re-binds as the found user with the supplied password — that bind
   **is** the credential check.
4. On success Callman issues its normal session. A first-time directory user
   is created automatically, with no local password. If a local account
   already exists with the same email, the directory identity links to it.

The end user's password is used for that one bind and is never stored or
logged.

> **Account linking is by email and is not verified.** If a local account
> `alice@acme.local` already exists, whoever controls the directory entry with
> that email inherits it. Review existing local accounts before enabling LDAP
> on a deployment that has been running for a while.

---

## 6. Troubleshooting

Most problems are reported directly by **Test connection**, with the fix in
the message. Beyond that:

| Symptom | Likely cause |
|---|---|
| Test: "Nothing is listening on that address" / fails instantly at 0 ms | The URL says `localhost`. Callman runs in containers, where `localhost` is the container itself. If your directory runs on the machine hosting Callman, use `ldap://host.docker.internal:389`; otherwise use its real hostname. |
| Test: "server name could not be resolved" | Wrong host, or the container cannot reach your DNS. |
| Test: "refused the connection" | Wrong port, or a firewall between this server and the directory. |
| Test: "TLS certificate could not be verified" | Private CA — paste its certificate into the **CA certificate** box. |
| Test: "rejected the service account credentials" | Wrong service account DN or password. |
| Test: "matched N entries" | The filter is not specific enough. It must match exactly one entry. |
| Test: "has no `mail` value" | That user has no email in the directory; Callman uses it as the account email. |
| A specific user cannot log in | The filter does not match them. Test with their username. |
| All directory logins fail after a working setup | The directory is unreachable, or the service account password expired or changed. |
| Nobody can log in at all | Open the admin panel with a local-password admin (those logins do not use LDAP) and re-enable email and password login. |

Saved settings not taking effect? Give it 30 seconds. A desktop app that is
already open may take up to 5 minutes to notice, or restart it.

---

## 7. Not available yet

- **Directory / SSO group → Callman role mapping** — all users currently
  receive the standard role. The groups your identity provider sends at an
  SSO sign-in are already stored on the user for the coming mapping.
- **SCIM provisioning** — accounts are created at the first sign-in (JIT).

---

## 8. Signing in to the admin panel with LDAP

The admin panel can use **the same LDAP connection** as above for its own
sign-in, so administrators do not need a separate panel password. Nothing is
configured twice, and the panel never creates accounts from the directory.

- **Add the administrator first.** Under **Admin Users → New admin** enter the
  email, an optional username and a role. Leave the password **empty** for an
  LDAP-only admin ("leave empty = LDAP only").
- They then sign in on the panel's normal login page (**Email or username** +
  their directory password). The directory is searched with your user filter
  using what they typed, the admin's username, then the admin's email — set the
  admin's username to their directory login (`jdoe`), or use a mail-based
  filter. Admins that also have a local password can use either.
- A directory user who is **not** an admin sees: *"Your directory account is
  valid, but you have not been added to this panel. Ask an administrator to
  add you under Admin Users."* (shown only after the directory accepted their
  password). Other failures are the generic "Invalid credentials".
- The first LDAP sign-in pins the admin to that directory identity; another
  directory entry with the same email cannot take over. If a person's
  directory account is recreated, use **Edit → Unlink the linked directory
  account**.
- Needs LDAP enabled on this screen **and** `CONNECTION_ENCRYPTION_KEY` set on
  the admin panel to the same value as the Callman backend. Otherwise panel LDAP
  sign-in is off and local passwords keep working.
- The panel always keeps at least one active `super_admin` **with a local
  password** (it refuses to demote, disable or delete the last one), so a
  directory outage cannot lock everyone out. Failed sign-ins are rate-limited
  per user and IP before they reach the directory, to protect directory
  accounts from lock-outs.


---

## 9. Single sign-on (SSO): OIDC and SAML 2.0

Admin panel → **Authentication** → **Single sign-on (SSO)**. Several providers
can be live at once; each becomes a **Continue with …** button on the desktop
sign-in screen. The sign-in itself happens in the user's normal browser (where
the company's IdP session, Kerberos/Windows sign-in or MFA already works); the
desktop waits and picks the session up when the browser comes back.

1. Set **Public URL** — the address browsers use to reach the Callman API,
   e.g. `https://callman.corp.internal` (the same host the desktops use). Without
   it no SSO button is shown.
2. **Add OIDC provider** (Keycloak, Microsoft Entra ID, AD FS 2016+, Okta,
   Ping) or **Add SAML provider** (AD FS, Entra ID, Okta, Keycloak, Shibboleth).
3. Register Callman at your identity provider with the values the panel shows
   in **Give this to your identity provider**:

| | OIDC | SAML |
|---|---|---|
| Callback | Redirect URI `<public URL>/api/auth/sso/<id>/callback` | ACS URL (HTTP-POST) `<public URL>/api/auth/sso/<id>/acs` |
| Identity | Client ID + client secret (confidential client; PKCE S256 is always sent) | SP entity ID `<public URL>/api/auth/sso/<id>` — or import the SP metadata from **Download SP metadata** |
| Claims / attributes | `openid email profile` scopes; `email`, `name`, optional `groups` | NameID email format; attributes `email`, `displayName` (or `firstName` + `lastName`), optional `groups` |
| Callman needs | Issuer URL (discovery at `<issuer>/.well-known/openid-configuration`) | IdP SSO URL (HTTP-Redirect) + the IdP signing certificate (PEM) |

Typical issuer URLs: Keycloak `https://<host>/realms/<realm>`, Entra ID
`https://login.microsoftonline.com/<tenant-id>/v2.0`, AD FS
`https://<adfs-host>/adfs`, Okta `https://<org>.okta.com/oauth2/default`.

**Accounts.** The first SSO sign-in of a person either links to the Callman
account with the same email (**Link to an existing account with the same
email**, on by default) or creates one (**Create accounts automatically**, on
by default; the licence's user count applies). **Allowed email domains**
restricts who can come in through that provider. An identity provider that
reports `email_verified: false` is refused unless you allow it.

**SSO only.** You can turn email-and-password and LDAP sign-in off once an SSO
provider is live — the desktop then shows only the SSO buttons. Keep an admin
panel account with a local password: the panel's own sign-in does not use SSO.

**Security.** OIDC: state, nonce and PKCE; the ID token's signature (JWKS),
issuer, audience and expiry are checked. SAML: the response must be signed with
the pasted certificate, address this SP (audience, destination), answer a
request Callman made (InResponseTo) and be inside its validity window. Client
secrets are encrypted with `CONNECTION_ENCRYPTION_KEY` and never shown again.

**Network.** The backend must reach the IdP's discovery, token and JWKS
endpoints (OIDC, HTTPS); browsers must reach both the IdP and the public URL.
See [NETWORK.md](NETWORK.md).

**Local test fixture** (development): `infra/sso-email` in the Callman
workspace runs Keycloak with a ready realm (OIDC client `callman`, a SAML
client, users alice / bob / carol) and Mailpit.

---

## 10. Sign-in verification (emailed code)

Admin panel → **Authentication** → **Sign-in verification (email code)**. After
a correct password (email and password, and/or LDAP) — and optionally after
SSO — Callman emails a 6-digit code and the desktop asks for it. Off by
default; it needs **Email delivery** set up first ([EMAIL.md](EMAIL.md)).

| Setting | Default | Meaning |
|---|---|---|
| Require a code for email and password sign-in | off | Local Callman accounts |
| Require a code for directory (LDAP) sign-in | off | LDAP users (their `mail` attribute must be filled) |
| Require a code after SSO sign-in | off | Usually left off — the IdP does its own MFA |
| Who | Everyone | Or only the listed email addresses (a pilot group) |
| Code lifetime | 5 min | 1–30 min; the whole sign-in can take up to 15 min |
| Wrong codes allowed | 5 | Then the user signs in again |
| Wait before a new code | 60 s | 15–600 s; up to 5 new codes per sign-in |
| Remember this device | 0 days | 0 = every sign-in; up to 90 days per desktop |

What users see: after the password, "Check your email" with six boxes; the
mail shows the code, the account, the device and the IP, and a "Wasn't you?"
warning. If the mail cannot be sent the sign-in stops with a clear message —
it never lets the person in without the code. Desktops older than the version
that brought this feature show "A sign-in code was sent to your email. Update
Callman desktop to enter it." and cannot sign in until they are updated.

**Password reset by email.** With **Email delivery → Notifications →
Password reset code** on and no external "Forgot password?" link set, local
accounts can reset their password in the desktop with an emailed code. LDAP
and SSO passwords stay in your directory.
