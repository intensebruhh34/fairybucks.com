# Fairybucks v5 — final activation review (NOT a release)

Date prepared: 2026-11-28  
Operator: ITS Security  
**Status: REVIEW ONLY — public enrollment MUST remain closed.**

This document is a coordinated launch implementation specification, not permission to merge or activate. PR #76 remains a separate draft, containing intentionally non-executable SQL. **Do not execute PR #76's SQL or merge this PR as an activation shortcut.**

## Current confirmed live posture

- Parent notice version 5 exists.
- In `private.fairybucks_privacy_release`, `notice_ready=false`, `email_method_reviewed=false`, `enforcement_enabled=false`.
- In `site-contact.js`, `privacyNoticeReviewed=false`, `parentPermissionEnabled=false`.
- The `parent-permission-email` Edge Function independently checks `PARENT_EMAIL_PERMISSION_ENABLED`; the existing rehearsal flag is a restricted test path, not a public enrollment mechanism.
- Existing `tests/launch-staging-preflight.mjs` actively asserts that public switches remain OFF.

## Operator-reported tests (2026-11-28)

- Mobile homepage/portal/child-mode walkthrough: passed.
- Second-family isolation: passed.
- Disposable parent-account deletion: passed.
- Live password-reset email received: passed.
- Parent permission withdrawal blocked Child Mode; email reapproval restored access: passed.
- Denial/nonapproval blocked Child Mode: passed.
- Isolated automated tests cover expired request/child-session behavior; **no fresh real expired-email-link end-to-end test was completed**.
- Supabase confirmation scheduler was running successfully; prior verification and withdrawals were recorded.

These results support readiness but do not constitute an independent security or legal certification.

## Mandatory gates BEFORE enabling public enrollment

1. Retain a private, dated determination from qualified counsel/safe-harbor or other appropriately qualified review that the actual parental-consent method is eligible for this service and data flows. Operator signoff alone does not establish legal suitability.
2. Complete the provider/third-party child-facing network and privacy assessment, including jsDelivr, Netlify, Supabase and Resend. Review actual child-mode browser network requests. Retain provider assurances privately.
3. Confirm that v5 notice wording/hash match all three deployed Edge Function snapshots and server-side consent records.
4. Verify with fictional accounts that anonymous, other-parent, withdrawn, denied, expired and replayed authorizations fail closed. Confirm separate delayed confirmation, delivery/bounce failure handling, and no dollar prices in child surfaces.
5. Record acceptance of Supabase Free backup/recovery risk; no tested recovery is claimed.
6. Obtain **separate written owner approval** for production release PR merge, Edge/environment changes and activation SQL.

## Exact code and configuration changes for the later production activation PR

**These are proposed actions, NOT changes in this review PR.**

A. Website (`site-contact.js`), only when coordinated with server readiness:
```js
privacyNoticeReviewed: true,
parentPermissionEnabled: true,
```

B. Replace staging-only assertions in `tests/launch-staging-preflight.mjs` with launch-specific tests proving both site flags ON and v5 notice/hash/Edge snapshot parity; preserve child money/merchant checks and network privacy checks. Do not weaken existing authorization tests.

C. Review and coordinate the `PARENT_EMAIL_PERMISSION_ENABLED=true` Edge Function environment switch; ensure rehearsal mode cannot grant broader access. Confirm the deployed function versions, real mail delivery, secrets and bounce visibility. **No Edge switch was changed by this PR.**

D. Independently approve and execute a transactionally guarded activation against singleton `private.fairybucks_privacy_release`, setting `notice_ready=true`, `email_method_reviewed=true`, `enforcement_enabled=true` only after all preconditions pass. Validate notice v5 and matching hash, expected prior OFF state and single-row update; log evidence without personal data. **Do not run the SQL template in #76 (it intentionally raises and rolls back).** No SQL was run for activation by this PR.

E. Coordinate sequencing under a monitored maintenance window to avoid a period when website gates are open while server/Edge consent protection is unavailable. During and after cutover, verify a brand-new parent can sign up, confirm email, request and approve parental permission, receive confirmation, and enter Child Mode; verify unapproved parents remain blocked.

## Abort/rollback

On any mismatch or unexpected access: stop new enrollment immediately and invalidate affected child sessions; preserve consent enforcement. Never turn consent enforcement OFF to make the website function. Revert public frontend and Edge enrollment switches in a coordinated manner, inspect logs, and re-test before reopening.

## Final owner go/no-go

- [ ] Consent method and provider assurance evidence retained privately
- [ ] Child network and fresh v5 negative tests verified
- [ ] Email and confirmation handling verified
- [ ] Recovery risk acknowledged
- [ ] Final implementation PR separately reviewed
- [ ] Explicit written approval for each production change

**No user data, authorization token, password or PIN should be committed to the repository.**

## Remote network/privacy verification — 2026-11-28 (read-only)

Evidence inspected: `child.html`, `child-vault.js`, `child-session.js`, `auth-config.js`, `auth.html`, `permission.html`, `tests/child-network-privacy.mjs` on `main`, current Netlify project/deployment, and Netlify request analytics.

- Child Mode loads local `/vault-theme.css`, `/auth-config.js`, and `/child-vault.js`; child modules import local same-origin JS only. No external auto-loaded image/script/style URL is specified by these child page files.
- Child Mode explicitly POSTs to `https://cuyrujodyxpxzkdwxstk.supabase.co/rest/v1/rpc/fairybucks_child_action`. The fetch opts out of cookies (`credentials:'omit'`), requests `cache:'no-store'` and `referrerPolicy:'no-referrer'`; child.html also sets no-referrer meta. The child session token is in sessionStorage, not long-lived localStorage.
- Parent auth page uses the Supabase JavaScript SDK from `https://cdn.jsdelivr.net`; this is parent-facing and must be reflected in vendor/privacy review.
- The static regression `tests/child-network-privacy.mjs` guards against known tracking endpoints/writers and remote child imports. This **does not capture network requests from a real browser**, SDK behavior, browser extensions, provider logs, or tracking at infrastructure level.
- Netlify project reports published deploy `ready`. The available Netlify URL analytics listed hosted assets, including deploy-preview pages. Those logs see requests to Netlify, not the browser's Supabase or other third-party outbound requests. **Do not claim HAR/network verification complete.**
- Live Supabase release flags remained OFF during this inspection.

**Result:** Static code and hosting privacy review *completed, with no unexpected child-page third-party endpoint found in the inspected code*. Browser traffic inspection and independently supported consent-method/provider determination remain OPEN. No activation signoff is implied.
