# Text it To Me Doc — Wiki

Reference notes and design explanations for the serverless prescription-reader / medication-reminder app.

## Pages

- [[Client Storage vs. AWS Infrastructure|Client-Storage-vs-AWS-Infrastructure]] — what "storage" means in the session model (browser `localStorage`) vs. AWS server-side storage (AL2023/EBS), and how the no-login session + magic link work.
- [[Cloudflare Turnstile Setup|Cloudflare-Turnstile-Setup]] — how the public `/notify-test` endpoint is protected with Cloudflare Turnstile, including frontend/backend configuration and QA checks.
- [[Security & Secrets|Security-and-Secrets]] — how `MagicLinkSecret` and other SAM secrets are generated, stored in AWS Secrets Manager, and passed at deploy time.
- [[AI Chatbot Mechanism|AI-Chatbot-Mechanism]] — architecture and request flow of the medication-helper chatbot: where the code lives, the three execution modes (production Sonnet 4.6 / preview Haiku / demo), and the full message lifecycle, with a draw.io diagram.
- [[AI Topic Constraints|AI-Topic-Constraints]] — how the chatbot is limited to prescription-only topics through system prompt engineering: the constraints applied, how each one works, and what the design does not cover.
- [[Custom Domain Setup|Custom-Domain-Setup]] — how to attach a custom subdomain (e.g. `textit2medoc.jaycloud.net`) to the Amplify app, why the `AppUrl` SAM parameter exists, and the full provisioning procedure.
- [[Async/Await in This Codebase|Async-Await-In-This-Codebase]] — what `async/await` means, why every Lambda handler uses it, and how `Promise.all` vs `Promise.allSettled` are used differently across the app.

---

For deployment, troubleshooting, and teardown, see the repo's `README.md` and `TROUBLESHOOTING.md`. For roadmap / design tradeoffs, see the [Project board](https://github.com/users/jaycp30/projects/1).
