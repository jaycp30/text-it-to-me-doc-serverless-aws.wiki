# Security & Secrets

How application secrets are managed in Text it To Me Doc, and what each one does.

---

## MagicLinkSecret

### What it is and why it exists

`MagicLinkSecret` is an HMAC-SHA256 signing key used to generate and verify **signed session tokens** — the credentials embedded in email magic links and stored in the browser after a prescription upload.

Before this was added, email links used a raw `userId` in the URL (`?session=userId`), which behaves like a bearer token. Anyone who had the URL could fetch another user's medication schedule or cancel their reminders. Signed tokens close that gap: knowing a `userId` alone is no longer enough — you also need the HMAC signature, which only the server can produce.

Every signed token encodes `{ uid, exp }` and expires after **90 days**. Expired or tampered tokens return a `401` and show the user a friendly "This link has expired" screen.

The secret is used by four Lambda functions:

| Function | Usage |
|---|---|
| `rx-process-prescription` | Signs a token after a successful upload; returns it in the `/process` response so the browser can store it |
| `rx-notify-user` | Signs a fresh token for every outbound email — used in "View my schedule" buttons and unsubscribe footer links |
| `rx-get-schedules` | Verifies the token from `?token=` before returning schedule data |
| `rx-cancel-reminders` | Verifies the token from `?token=` before cancelling reminders |

---

### Generating a value

Run either of these in your terminal — both produce a cryptographically random 32-byte string:

```bash
# Option A — openssl (available on macOS/Linux)
openssl rand -base64 32

# Option B — Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

The output (e.g. `K7gNU3sdo+OL0wNhqoVWhr3g6s1xYv72ol/pe/Unols=`) is your secret. **Never commit it to the repo.**

---

### Where it is stored

The real value is stored in **AWS Secrets Manager** in `ap-northeast-1`. Retrieve it from the console or CLI when you need it for a deploy — do not save it in `.env` files, config docs, or issue comments.

---

### Consequence of rotating it

If you change `MagicLinkSecret` and redeploy, **all existing signed tokens are immediately invalidated**:

- Email links from previous emails will show the "This link has expired" screen.
- Browser-stored tokens (`rxreader.sessionToken` in `localStorage`) will fail verification.
- Users will need to re-upload a prescription to get a new signed token.

Only rotate the secret if you have reason to believe it was compromised. Routine deploys should reuse the same value.

---

### `sam deploy` parameter pattern

Pass the secret at deploy time using `--parameter-overrides`. Always use the real value from Secrets Manager — never a placeholder in production.

```bash
sam build
sam deploy --parameter-overrides \
  BedrockModelId="jp.anthropic.claude-sonnet-4-6" \
  SesFromEmail="noreply@example.com" \
  TurnstileSecretKey="<your-turnstile-secret>" \
  MagicLinkSecret="<value-from-secrets-manager>"
```

> **Note:** `MagicLinkSecret` is declared `NoEcho: true` in `template.yaml`, so it will not appear in CloudFormation console output or logs.

---

## Cloudflare Turnstile Secret

See [[Cloudflare Turnstile Setup|Cloudflare-Turnstile-Setup]] for how `TurnstileSecretKey` is generated, stored, and used.
