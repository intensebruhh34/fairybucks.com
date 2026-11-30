# PROPOSED v5 PUBLIC ACTIVATION — DO NOT MERGE OR RUN YET

This is the *actual code-change candidate* for the public parent-permission launch, prepared for operator review. It is **NOT** permission to open enrollment, and GitHub/Netlify preview URLs must not be advertised. All live Supabase/Edge enrollment settings remain disabled.

## Proposed website changes
- `site-contact.js`: both `privacyNoticeReviewed` and `parentPermissionEnabled` change from `false` to `true`.
- `tests/launch-staging-preflight.mjs`: checks the intended public-launch configuration (notice v5 / all three Edge notice snapshots / child money and privacy constraints).
- **Do not merge independently.** Website flags alone do not establish permission or protect users.

## Release gates — independent approval required
- [ ] Document actual review/evidence that this precise email-plus parental permission method meets applicable child privacy/consent obligations for the product and providers. Operator enthusiasm or delayed testing is not a substitute.
- [ ] Examine actual child-mode browser network requests and vendor assurances. Static source inspection and Netlify-only logs do not provide a full HAR.
- [ ] Confirm anonymous, expired/replayed/mismatched email links, unapproved users, withdrawn parents and expired child sessions fail closed; confirm delayed confirmation and delivery failure handling.
- [ ] Retain accepted risk decision for deferred Supabase Free backup/recovery.
- [ ] Explicitly authorize each production change separately (website PR merge, Supabase Edge setting and database flag update).

## Coordinated production change — only AFTER gates pass
1. Verify live notice version 5 and exact hash; confirm Edge function snapshots match.
2. Validate that server consent enforcement, email delivery and provider secrets are ready. Before publication, coordinate setting the Edge env `PARENT_EMAIL_PERMISSION_ENABLED=true` without widening rehearsal permissions.
3. Using a separately approved, reviewed, transactionally guarded SQL change, update the singleton `private.fairybucks_privacy_release` row: `notice_ready=true`, `email_method_reviewed=true`, `enforcement_enabled=true`. **No SQL is included/executed in this PR.** The older PR #76 SQL is deliberately non-executable and must never be used as live activation.
4. Only then approve the final website merge / Netlify publish. Immediately validate a fresh family's email confirmation and explicit parental consent, handoff, denial, withdrawal, and family isolation.
5. If anything fails, stop **new enrollment**, preserve server-side child permission checks and invalidate affected child sessions. Revert only the coordinated public enrollment exposure; never disable consent enforcement as a workaround.

## Review status
- Completed Nov 28: manual mobile flow, second-family isolation, account deletion, permission emails, withdrawal/reapproval and denial.
- Covered by isolated tests, not a fresh live expired-email-link test: expiration behavior.
- Inspected in source: child-side resources are local to Netlify and a Supabase RPC; parent auth loads jsDelivr. **Actual browser request capture remains unverified.**
- Provider/legal consent-method evidence remains not independently verified.
- Production release remains OFF. **Never describe this draft as launched.**

Sensitive keys, parent accounts, tokens, PINs and consent identifiers must not be included in public PR files.
