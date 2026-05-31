# Cloudflare Turnstile Setup

This page documents how Turnstile was added to protect the public **Send test notification** flow.

## Why Turnstile Was Added

The app has a public endpoint:

```text
POST /notify-test
```

That route sends an immediate email or SMS through the same `NotifyUser` Lambda used by real reminders. Even with API Gateway throttling, an unauthenticated public email/SMS endpoint is an abuse and sender-reputation risk.

Turnstile adds a lightweight human-verification check before the browser can call `/notify-test`.

## What Turnstile Protects

Turnstile protects only the manual **Send test notification** button.

It does **not** affect:

- Server-side subscription confirmation emails sent by `ProcessPrescription`
- EventBridge dose reminders
- Daily summary reminders
- Unsubscribe links
- Schedule restore links

Those flows invoke backend Lambdas directly or use different API routes, so they do not need a browser challenge.

## Cloudflare Configuration

In the Cloudflare dashboard:

1. Open **Turnstile**.
2. Create a widget for this app.
3. Add the production Amplify hostname:

```text
main.d3bj6u7583ielg.amplifyapp.com
```

4. Copy the generated **site key** and **secret key**.

The site key is safe to expose in frontend JavaScript. The secret key must stay server-side.

## Amplify Environment Variable

In Amplify Hosting, add the site key:

```text
VITE_TURNSTILE_SITE_KEY=sample-site-key-qwerty12345
```

Then redeploy Amplify so Vite bakes the environment variable into the static frontend bundle.

## SAM Backend Parameter

The backend validates Turnstile tokens in `NotifyUser` before allowing public `type: "test"` sends.

Deploy the backend with the Turnstile secret as a SAM parameter:

```bash
sam build
sam deploy --parameter-overrides \
  BedrockModelId="jp.anthropic.claude-sonnet-4-6" \
  SesFromEmail="noreply@example.com" \
  TurnstileSecretKey="sample-secret-keys-qwertt6788kjhg4575"
```

The `TurnstileSecretKey` value above is a placeholder. Do not commit or publish the real secret key.

## Frontend Behavior

When `VITE_TURNSTILE_SITE_KEY` is configured:

1. The reminder details panel loads the Turnstile script.
2. The Turnstile widget appears above **Send test notification**.
3. After success, Turnstile returns a token.
4. The frontend sends that token as `turnstileToken` in the `/notify-test` payload.
5. The test button resets the challenge after success or failure because Turnstile tokens are single-use.

If the site key is missing in a deployed backend environment, the test-notification button is disabled and the app shows a configuration warning.

## Backend Behavior

`NotifyUser` checks only browser-originated HTTP test sends:

```text
http event + type === "test"
```

For those requests, it calls:

```text
https://challenges.cloudflare.com/turnstile/v0/siteverify
```

Validation sends:

- `secret` — backend-only Turnstile secret
- `response` — browser token from the Turnstile widget
- `remoteip` — API Gateway source IP when available
- `idempotency_key` — random UUID for Cloudflare validation retries

If validation fails, the endpoint returns:

```text
HTTP 403
{"error":"Human verification failed. Please try again."}
```

## QA Checks

### UI Success Path

1. Open the live app.
2. Upload/select a prescription image so the reminder details panel appears.
3. Confirm the Turnstile widget appears.
4. Complete the challenge.
5. Click **Send test notification**.
6. Confirm the test email arrives.

### Direct API Abuse Check

Calling `/notify-test` directly without a Turnstile token should fail:

```bash
curl -i -X POST https://dr4auuv5p7.execute-api.ap-northeast-1.amazonaws.com/v1/notify-test \
  -H 'Content-Type: application/json' \
  -d '{"type":"test","notificationMethod":"email","contactInfo":"you+turnstile-direct-test@example.com"}'
```

Expected result:

```text
HTTP/2 403
{"error":"Human verification failed. Please try again."}
```

## Files Involved

| File | Purpose |
|---|---|
| `frontend/src/App.jsx` | Loads Turnstile, renders the widget, sends `turnstileToken` |
| `backend/functions/notifyUser/index.js` | Validates Turnstile token before public test sends |
| `template.yaml` | Adds `TurnstileSecretKey` parameter and `TURNSTILE_SECRET_KEY` env var |
| `README.md` / `DEPLOY.md` | Documents env vars and deploy command |

## Adding a New Hostname (Custom Domain)

Cloudflare Turnstile validates the widget's hostname at challenge time. If the app is served from a new domain — for example after setting up a custom domain like `textit2medoc.jaycloud.net` — the Turnstile widget will fail to load with an "Unable to connect to website" error until the new hostname is whitelisted.

**Symptom:** the Turnstile widget area shows a Cloudflare error frame and the Send test notification button stays disabled.

**Fix:**

1. Cloudflare Dashboard → **Turnstile** → find your widget → **Edit Widget**
2. Add the new hostname to the allowed hostnames list (e.g. `textit2medoc.jaycloud.net`)
3. Save

No code changes, no redeploy, and no change to the site key or secret key are needed. The same widget credentials work across all whitelisted hostnames. Changes take effect immediately.

**Keep both hostnames listed** if you want the Turnstile widget to work on both the custom domain and the original `*.amplifyapp.com` URL — Amplify serves both simultaneously.

## Security Notes

- The Turnstile **site key** belongs in Amplify environment variables.
- The Turnstile **secret key** belongs only in the backend SAM parameter.
- Do not store the real secret in `samconfig.toml`, README, wiki, git history, or frontend env vars.
- Turnstile is an abuse-control layer, not user authentication.
