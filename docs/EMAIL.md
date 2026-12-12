# Email delivery (SMTP)

Callman on-prem sends mail through **your** mail server — Exchange, Office 365,
a Postfix relay, Amazon SES or anything that speaks SMTP. Nothing is sent until
an administrator sets it up and switches individual emails on.

## Set it up

Admin panel → **Email delivery** → **Server**.

| Field | Notes |
|---|---|
| Use our own mail server (SMTP) | Master switch. Off = Callman sends no mail at all |
| Preset | Fills host, port and encryption for Office 365, Gmail / Google Workspace, Amazon SES, Exchange on-premises or an internal relay |
| Mail server, Port | e.g. `smtp.office365.com` `587`, `mail.corp.internal` `25` |
| Encryption | STARTTLS when the server offers it (587) · STARTTLS required · SSL/TLS (465) · None (internal relay) |
| Allow an untrusted certificate / Private CA | For a relay with an internal certificate: paste the CA (PEM) rather than allowing any certificate |
| Username, Password | Leave the username empty for an anonymous relay. The password is encrypted with `CONNECTION_ENCRYPTION_KEY` and never shown again |
| From name, From address, Reply-to | The sender people see, e.g. `Callman <callman@corp.internal>` |

**Save & connect** stores the settings and logs in to the server; the result
(or the reason it failed: wrong password, certificate, unknown host, refused,
timeout) is shown at once. **Send a test email** sends a real message.

The backend, the worker and the UI runner pick the settings up within 30
seconds (the panel also tells the API at once).

## Choose which emails are sent

**Email delivery** → **Notifications**. Every email is **off** until you switch
it on:

| Email | Sent when | To |
|---|---|---|
| Welcome | A Callman account is created (registration, first LDAP or SSO sign-in) | The new user |
| Workspace membership | Someone is added to a workspace or their role there changes | That member |
| Review requested | A scenario, UI test, pipeline collection or folder deletion is submitted for approval | The approvers |
| Review decision | It is approved, sent back for changes or rejected | The submitter |
| Scheduled run failed | A scheduled scenario / UI-test run ends failed (after its retries, once per run) | The schedule's owner |
| Scheduled run passing again | The first pass after an emailed failure | The schedule's owner |
| Release reminder | A release-calendar reminder fires | Every user |
| Licence expiring | 30, 14, 7 and 1 days before the licence ends | Admin panel administrators |
| Password reset code | A user asks for a reset code (local accounts) | That user |

The **sign-in code** is governed by Authentication → Sign-in verification
([AUTH_SETUP.md](AUTH_SETUP.md#10-sign-in-verification-emailed-code)).

## Delivery and the Email log

Each mail is sent immediately. If the server cannot be reached, a notification
is retried after 1, 5, 15 and 60 minutes and given up after 24 hours (sign-in
and reset codes are never retried later — a late code is useless). Mails to
several people go out as Bcc, at most 50 recipients per message.

**Email delivery** → **Email log** lists every attempt for 90 days: time,
email, recipients, subject, sent / queued / failed and the server's error.
Message bodies are not stored.

## Network

The backend and the worker connect to your mail server (25, 465 or 587); the
admin panel connects too for **Save & connect** and **Send a test email**. See
[NETWORK.md](NETWORK.md).
