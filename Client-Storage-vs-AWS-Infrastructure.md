# Client Storage vs. AWS Infrastructure

A common point of confusion: when this project talks about **"storage"** in the context of user sessions, it means the **browser's `localStorage`** — *not* any AWS server-side storage like the Amazon Linux 2023 (AL2023) / EBS volume of a compute environment.

## The two very different "storages"

| "Storage" | What it actually is | Where it lives |
|---|---|---|
| **`localStorage`** (the one we mean) | A browser key-value store via `window.localStorage` | The **end user's browser**, on their phone/laptop |
| **AL2023 / EBS** | The Linux OS + disk of a *compute* environment | A server / build container inside AWS |

## Why AL2023 / EBS is not involved at runtime

The frontend is a **static site**. AWS Amplify Hosting builds the Vite output once and serves the resulting HTML/JS/CSS over its CDN. There is **no per-user server-side disk at runtime**.

- AL2023 / EBS would only ever be the **ephemeral build container** that runs `amplify.yml` during a deploy.
- That container is **wiped after the build** — it never holds any user data.

## What actually lives in the browser

Only two small keys are kept in `localStorage`, scoped to the Amplify origin (~5–10 MB limit, persists until the user clears browser data):

- `rxreader.userId` — the anonymous, per-browser identity (no login system)
- `rxreader.reminderDetails` — notification method, contact info, timezone

## Where the real data lives

The actual prescription and schedule data lives **server-side in DynamoDB**, keyed by that `userId`:

- `rx-prescriptions`
- `rx-schedules`

## The data flow

```text
Browser localStorage:  userId  ──────────────┐
                                              ▼
GET /schedules?userId=…  →  Lambda  →  DynamoDB  →  prescription / medications
```

## Why this matters for the cross-device magic link

A **different device** starts with **empty `localStorage`** — it has no `userId`. That is exactly why reminder emails embed a `?session={userId}` magic link:

1. The user opens the email link on any device.
2. The app reads the `userId` from the URL.
3. It writes that `userId` into *that device's* `localStorage`.
4. It fetches the prescription from DynamoDB via `GET /schedules?userId=…`.

AL2023 / EBS plays no part in any of this — the identity travels in the URL, and the data is served from DynamoDB.

## Key takeaway

> "Storage" in this app's session model = **browser `localStorage`** (client-side, per-device). The durable record of truth is **DynamoDB** (server-side). Amplify only serves static files; its build-time AL2023/EBS environment never stores user data.
