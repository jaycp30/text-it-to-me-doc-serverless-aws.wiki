# Custom Domain Setup

How to attach a custom domain (e.g. `textit2medoc.jaycloud.net`) to the Amplify-hosted frontend, and why the `AppUrl` SAM parameter exists.

---

## Why a custom domain instead of the Amplify URL

When Amplify first deploys your app it gives you a generated URL like `https://main.d3bj6u7583ielg.amplifyapp.com`. That URL works, but:

- It's not human-readable or shareable
- It leaks the internal Amplify app ID
- It's harder to remember for users who receive it in reminder emails

A custom subdomain (e.g. `textit2medoc.jaycloud.net`) is cleaner, stays stable if you ever migrate hosting providers, and looks more intentional in email magic links.

---

## How `AppUrl` makes this portable

The frontend URL appears in three places in the backend:

| Location | Why it matters |
|---|---|
| `APP_URL` global Lambda env var | `notifyUser` uses it to build magic links in every reminder email |
| S3 bucket CORS `AllowedOrigins` | Allows the browser to upload prescription images directly to S3 |
| API Gateway CORS `AllowOrigins` | Allows the browser to call the backend API |

Rather than hardcoding the URL in `template.yaml`, it is a SAM parameter — `AppUrl` — so anyone cloning the repo sets their own URL at deploy time without touching the template. The default is `https://localhost:5173` (Vite's local dev server) so local development works out of the box.

---

## Prerequisites

- A domain registered and hosted in **Route 53** in the same AWS account as Amplify
- The Amplify app is already deployed and showing a `*.amplifyapp.com` URL (Step 6 of `DEPLOY.md` complete)

---

## Procedure

### 1. Open Domain management

Amplify Console → your app → **Hosting → Domain management → Add domain**

### 2. Enter your root domain

Type the root domain (e.g. `jaycloud.net`). Amplify detects that it has a hosted zone in Route 53 and shows:

> ✅ Route53 domain selected — This domain has a hosted zone setup in Amazon Route53

Click **Configure domain**.

### 3. Configure the subdomain

On the subdomains screen you'll see two rows — the root domain and a subdomain row:

- **First row** (`https://jaycloud.net`) → click **Exclude root**. You don't want the root domain pointing at this app — it's used for other things (SES sender, other services).
- **Second row** → set the subdomain prefix to `textit2medoc`, confirm branch = `main`.
- **SSL** → keep **Amplify managed certificate**.

Click **Add domain**.

### 4. Wait for provisioning

Amplify works through three stages automatically — no manual Route 53 edits needed:

| Stage | What happens | Typical time |
|---|---|---|
| SSL creation | ACM issues a certificate for the subdomain | 5–10 min |
| SSL configuration | Amplify adds the CNAME validation record to Route 53 | 1–2 min |
| Domain activation | The subdomain CNAME goes live | 15–30 min total |

You can refresh the Domain management page to check progress. The provisioning runs on AWS's side — refreshing the page is safe and doesn't interrupt anything.

Once complete, the status shows **Available** and the table shows:

| URL | Branch |
|---|---|
| https://textit2medoc.jaycloud.net | main |

### 5. Redeploy the backend with the new URL

The SAM backend needs to know the new URL so that CORS rules accept requests from it and email magic links point to it. Run:

```bash
sam build && sam deploy --parameter-overrides \
  "AppUrl=https://textit2medoc.jaycloud.net" \
  "BedrockModelId=jp.anthropic.claude-sonnet-4-6" \
  "SesFromEmail=noreply@jaycloud.net" \
  "TurnstileSecretKey=<your-key>" \
  "MagicLinkSecret=<from-secrets-manager>"
```

This is a single deploy that updates all three locations (env var, S3 CORS, API Gateway CORS) at once.

> The original `*.amplifyapp.com` URL continues to work — Amplify serves both URLs simultaneously. However, the backend CORS rules will only allow the URL set as `AppUrl`, so the old URL will get CORS errors if you try to use the app from it after this redeploy. That's expected and correct.

### 6. Verify

Open `https://textit2medoc.jaycloud.net` in your browser. The app should load, the upload flow should work, and reminder emails should contain magic links pointing to `textit2medoc.jaycloud.net`.

---

## Updating the domain later

If you ever change the custom domain or switch to a different one:

1. Update `AppUrl` in your next `sam deploy` command
2. In Amplify Console → Domain management → remove the old domain and add the new one

Existing signed session tokens embedded in old emails will still work as long as `MagicLinkSecret` hasn't changed — they store the userId, not the domain. Only the link URL in future emails will use the new domain.
