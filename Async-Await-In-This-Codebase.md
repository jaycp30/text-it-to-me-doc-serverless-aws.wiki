# Async/Await in This Codebase

## The Problem It Solves

Every Lambda in this app talks to at least one external service — S3, DynamoDB, Amazon Bedrock, EventBridge Scheduler, SES, or SNS. Every one of those calls goes over a network and takes time. JavaScript is single-threaded, meaning it can only do one thing at a time. Without a way to pause and wait for a network call to finish, the code would move to the next line before the result came back — which would break everything.

`async/await` is how JavaScript handles this. It lets the code read top-to-bottom in a natural sequence while still waiting for slow operations to complete before moving on.

---

## What `async` and `await` Mean

```javascript
// Declaring a function as async means it can use await inside it
module.exports.handler = async (event) => {

  // await means: pause here, wait for this to finish, then continue
  const result = await dynamo.send(new QueryCommand(query));

  return { statusCode: 200, body: JSON.stringify(result) };
};
```

- `async` on the function declaration enables the use of `await` inside it.
- `await` on a line pauses execution at that point until the operation resolves, then resumes with the result.
- Without `await`, the call fires immediately and the next line runs before the result is back.

---

## Real Examples From This Codebase

### Sequential — one after another (processPrescription)

```javascript
// backend/functions/processPrescription/index.js

// Step 1: fetch images from S3 — wait for all pages to download
const images = await Promise.all(keys.map(getImageFromS3));

// Step 2: send images to Bedrock Claude — wait for the AI response
const rawResponse = await callBedrock(images);

// Step 3: write to DynamoDB — wait for the save to confirm
await dynamo.send(new PutCommand({ ... }));

// Step 4: create EventBridge schedules — wait for all to be created
await Promise.allSettled(dosesToSchedule.map(createDoseSchedule));
```

Each `await` pauses the function until that specific step finishes. The order is guaranteed — Bedrock is never called before the images are ready, and DynamoDB is never written before Claude responds.

---

### Parallel — all at once (getImageFromS3 + createDoseSchedule)

```javascript
// Fetch all prescription pages from S3 at the same time
const images = await Promise.all(keys.map(getImageFromS3));
```

`Promise.all` fires every S3 fetch simultaneously and waits for all of them to finish. This is faster than fetching each page one by one — for a 5-page prescription, it saves 4× the round-trip time.

The same pattern is used when creating EventBridge Scheduler rules for all dose times:

```javascript
const results = await Promise.allSettled(
  dosesToSchedule.map((dose) => createDoseSchedule({ ... }))
);
```

`Promise.allSettled` (instead of `Promise.all`) is used here because a single failing dose schedule should not abort the others — it logs the failure and moves on, rather than throwing.

---

### Frontend — waiting for API calls (App.jsx)

```javascript
// frontend/src/App.jsx

async function handleUpload(files, reminderDetails) {
  // Wait for the presigned URL from the backend
  const urlRes = await fetch(`${API_BASE}/upload-url`, { method: 'POST', ... });
  const { uploadUrl, imageKey } = await urlRes.json();

  // Wait for the image to upload to S3
  await fetch(uploadUrl, { method: 'PUT', body: file });

  // Wait for Claude to process the prescription
  const procRes = await fetch(`${API_BASE}/process`, { method: 'POST', ... });
  const processPayload = await procRes.json();
}
```

The upload flow has a strict order: get the URL first, upload the file second, process the prescription third. `await` enforces that sequence.

---

### Fire-and-forget — don't wait (subscription confirmation email)

```javascript
// backend/functions/processPrescription/index.js

// InvocationType: "Event" means async Lambda invoke — fire and don't wait
await lambda.send(new InvokeCommand({
  FunctionName: NOTIFIER_FUNCTION_ARN,
  InvocationType: "Event",
  Payload: Buffer.from(JSON.stringify({ type: "subscribed", ... })),
}));
```

This is a deliberate exception. The subscription confirmation email is sent by invoking `NotifyUser` asynchronously — the `ProcessPrescription` Lambda queues the email and immediately responds to the browser without waiting for the email to send. If the email fails, it doesn't fail the whole prescription upload. This is the right trade-off when a side effect is non-critical.

---

## `Promise.all` vs `Promise.allSettled`

| | `Promise.all` | `Promise.allSettled` |
|---|---|---|
| If one fails | Throws immediately, cancels the rest | Continues, collects all results |
| Use when | All must succeed (e.g. fetching required images) | Partial success is acceptable (e.g. scheduling doses) |
| Result | Array of resolved values | Array of `{ status, value/reason }` objects |

In this codebase:
- `Promise.all` is used for **fetching images** — if any page fails to load, there's no point calling Bedrock.
- `Promise.allSettled` is used for **creating dose schedules** — if one dose fails (e.g. EventBridge rejects a past timestamp), the rest should still be scheduled.

---

## Why Every Lambda Handler Is `async`

```javascript
module.exports.handler = async (event) => { ... };
```

Lambda itself supports async handlers natively — it waits for the returned Promise to resolve before sending the response to API Gateway. If the handler were not `async`, Lambda would return immediately (before any AWS SDK calls finished) and the response would always be empty or wrong.

---

## Summary

| Pattern | What it does | Where used |
|---|---|---|
| `await someCall()` | Pauses until one operation finishes | Every AWS SDK call in every Lambda |
| `await Promise.all([...])` | Fires multiple operations in parallel, waits for all | S3 image fetching, frontend multi-page upload |
| `await Promise.allSettled([...])` | Fires in parallel, collects results even if some fail | EventBridge dose schedule creation |
| `InvocationType: "Event"` + `await` | Queues an async Lambda invoke without waiting for it to run | Subscription confirmation email |
