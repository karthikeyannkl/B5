# BORNTOWIN5 (B5) — Registration Correction Package Only

**Package Scope:** Remove `FIRST MEMBER` default & enforce mandatory valid Referral Code and Joining PIN on registration.  
**Verified Against Live Worker Version:** `2ae30700-e88d-4a5c-adc9-0ddb1032294c`  

## Included Files & Destination Paths

Extract this ZIP into your BORNTOWIN5 project root folder, preserving the exact relative paths:

| File in ZIP | Destination Path in Project | Purpose |
|---|---|---|
| `public/index.html` | `<project-root>/public/index.html` | Main registration page — empty Referral ID field with `Enter Referral Code` placeholder, mandatory Referral Code & PIN validation, no `FIRST MEMBER` default |
| `public/member.html` | `<project-root>/public/member.html` | Member portal registration page — identical empty Referral ID field and strict validation |
| `src/b5-engine.js` | `<project-root>/src/b5-engine.js` | Backend Cloudflare Worker engine — rejects empty or `FIRST MEMBER` referral codes on `/api/member/referral-info/:id` and `/api/member/register`; requires valid existing Referral Code + valid available Joining PIN |

## Excluded Root Mirror Files (Not Required for Deployment)

Per `wrangler.toml` (`main = "src/worker.js"` and `[assets] directory = "./public"`), Cloudflare Workers deploys **only** from `./public` and `./src`:
- `index.html` (root mirror) — **Excluded** (unused by Cloudflare Workers Assets)
- `member.html` (root mirror) — **Excluded** (unused by Cloudflare Workers Assets)
- `b5-engine.js` (root mirror) — **Excluded** (`src/worker.js` imports `./b5-engine.js` from `./src/` only)

## Safe Replacement & Deployment Instructions

1. Back up your existing `public/index.html`, `public/member.html`, and `src/b5-engine.js`.
2. Copy the 3 files from this ZIP into the exact destination paths listed above (do **not** modify `wrangler.toml`, D1 database, or secrets).
3. Verify syntax locally:
   ```bash
   node -c src/b5-engine.js
   ```
4. Deploy to Cloudflare Workers (static assets + Worker script only — no D1 migration or reset):
   ```bash
   npx wrangler deploy
   ```
5. Confirm on the live registration page that the Referral ID field opens empty with `Enter Referral Code` placeholder and rejects blank or `FIRST MEMBER` submissions.
