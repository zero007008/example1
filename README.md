# FreeCode Academy

Live preview: https://freecode-academy.fieldjournal.workers.dev/

A free, career-focused programming and computer-science learning platform built on Cloudflare Workers + D1.

## Current implementation

- Responsive Burmese-first learning portal
- Course catalog and career roadmaps
- Real registration/login backed by Cloudflare D1
- Password hashing with PBKDF2-HMAC-SHA-256
- Random session tokens stored as SHA-256 hashes; HttpOnly, Secure, SameSite cookies
- Rate-limited registration/login attempts
- Persistent course enrollments, lesson progress, quiz attempts, and dashboard metrics
- Admin role allowlist via the `ADMIN_EMAILS` Worker variable
- C++ 150-lesson roadmap retained as a course track

## Deploy

The GitHub Actions validation workflow checks both JavaScript syntax and a Wrangler dry-run before changes are merged.

1. Install Node.js and the current Cloudflare CLI / Wrangler for this existing Wrangler-configured project.
2. Authenticate with the Cloudflare account that owns the D1 database.
3. Install Wrangler locally: `npm install --save-dev wrangler`.
4. Apply the database migration: `npx wrangler d1 migrations apply example1-academy-db --remote`.
5. Set the administrator allowlist (comma-separated email addresses) as a Worker secret: `npx wrangler secret put ADMIN_EMAILS`.
6. Deploy: `npx wrangler deploy`.

The Worker name is `freecode-academy`; after deployment, enable its `workers.dev` route or attach a domain in Cloudflare.

## Important security / product notes

- Passwords are never stored in plaintext. Do not add credentials, API tokens, or secrets to this repository.
- Email verification and password-reset email delivery are not enabled yet. They require an email delivery provider and a verified sending domain.
- The admin allowlist must be configured before the administrator creates an account. Do not grant admin role from a client-side field.
- This is the platform foundation, not a claim that every listed course is already a fully authored textbook. Units marked as roadmap outlines need complete lesson content, exercises, answer explanations, and grading rubrics before being represented as fully delivered instruction.
- All learning content is intended to remain free. Cloudflare plan limits and future email / code-execution services may have separate quotas or costs.
