# Together

Together's public front door and demand test at https://together.hyperdrift.io. It gathers launch registrations; the meeting product is the separate pilot app below. Read `MISSION.md`, `docs/VALIDATION_PLAN.md`, `docs/LANDING_PAGE.md` and `docs/SOURCE_REVIEW.md` before changing product scope or user-facing copy. The approved homepage, proposal and investor directions, and the French market's design, are recorded in `docs/LANDING_PAGE.md`.

The pilot app is a separate codebase, `https://github.com/wblauvac/Together` (Next.js and Supabase on Vercel). This page links to it from the header (`src/lib/pilot-app.ts`); changes inside the app belong to that repository.

## Product boundary

During appetite validation the page has no native app, accounts, swipe or discovery feeds, public profiles, in-product messaging, automated matching, AI-labelled features, social-CRM features, or launch logic beyond the EN (London) and FR markets. A request that would change the mission, audience, connection type, privacy boundary, safety model or success metric gets one focused alignment question to the founder first.

New dependencies need the founder's approval. The registration-and-confirmation journey (`tests/registration-flow.test.mjs`) is the one approved automated test; other changes rely on type-check and build.

## Markets and copy

Every registration and analytics event carries `market` (`en` | `fr`); each market has its own first-room counter (target 50, `src/components/launch-progress.tsx`) and admin section. The counter includes pending registrations so it matches the admin total. Current French strings still use *tu*; they change to impersonal copy through the founder's copy review, not in passing.

## Private surfaces

`/admin` is read-only, renders straight from the registration database and sits behind HTTP Basic Auth at nginx. The investor case is gated the same way. Both stay out of public navigation, indexing and the sitemap. The auth lives in infra `group_vars/apps.yml` (`nginx_extra_config` for together), not in the app, so a new private route needs its own nginx location there.

## Data and safety

- Collect only the consented launch email, an optional consented mobile number for invitation updates and the approved optional survey answers: natural place type, broad London area and adult eligibility.
- Email-linked answers follow the registration lifecycle and are deleted with it. Anonymous survey answers use a random browser ID only and expire after 30 days.
- Contact details, free-text intents, dating preferences, accessibility information and safety reports stay out of analytics.
- Participant contact details are shared only after explicit mutual permission. Safety reports stay apart from growth analytics and operator notes.
- Confidentiality and matching are promised only once storage, operator access, retention, deletion and reporting support the claim. Introductions wait for the trust-and-safety gate in `docs/VALIDATION_PLAN.md`.

## Measurement

The page optimises for `launch_interest_confirmed`. The build gate is 500 qualified London visits, 100 confirmed registrations and 15% confirmed conversion across at least three independent sources. If the product is built, its outcome is a connection cycle: meeting request → mutual opt-in → meeting confirmed → meeting attended → would repeat. Likes, matches, profile views and messages never count. A meeting guarantee is published only once its eligibility, timing, territory, remedy, pricing and operating capacity are approved and evidenced.

## Release

Production release follows the infra recipe in the HD workspace `meta/OPERATIONS.md` (Deployment): a worktree of infra origin/main, `target=hyperdrift_new`.
