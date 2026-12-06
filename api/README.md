# LipLip API contract

This folder is the **source of truth** for how the LipLip clients and the backend talk to each other.
The React web app, the Flutter app and the .NET API are all built against it.

| File | What it is |
|---|---|
| `openapi.yaml` | The public API: 97 operations in 19 areas, every request, response, enum and error. |
| `ai-service.yaml` | The internal contract between the .NET API and the AI team's speech-assessment service. |
| `api-reference.html` | The same contract as a readable website. Open it in a browser (needs internet for the viewer script). |
| `package.json` | Scripts to lint, run the mock servers, rebuild the docs and generate TypeScript types. |

## Quick start
```bash
cd api
npm install
npm run lint       # check the contract is valid
npm run mock       # fake LipLip API on http://localhost:4010
npm run mock:ai    # fake AI service on http://localhost:4011
npm run docs       # rebuild api-reference.html after a change
npm run types      # TypeScript types for the React app (liplip-api.d.ts)
```

The mock answers every endpoint with the examples in the contract, checks the request body and the
`Authorization` header, and returns `401` / `400` like the real API. To test an error screen, ask for it:
`curl -H "Prefer: code=409" ...`.

## How each team uses it
- **Backend (.NET):** implement the endpoints exactly as written: paths, field names, status codes and error
  `title`s. Compare your Swagger output (`/openapi/v1.json`) with this file before every PR.
- **Web (React):** develop against `npm run mock`. Generate types with `npm run types` (or `openapi-typescript`
  in the web repo) and use them for every request, so a renamed field breaks the build instead of the screen.
  Switch to the real API by changing one base-URL variable.
- **Mobile (Flutter):** develop against the same mock. Generate a Dart client with OpenAPI Generator
  (`dart-dio`), or write the models by hand from `components/schemas`.
- **AI:** build the service behind `ai-service.yaml`. The backend calls `POST /v1/assess`; until your service is
  ready it uses `npm run mock:ai`.

## Rules for changing the contract
1. **Contract first.** Open a pull request in `liplip-docs` that changes `openapi.yaml`, then write code.
2. The PR needs approval from **backend + web + mobile** (and AI for `ai-service.yaml`).
3. Run `npm run lint` and `npm run docs` before pushing.
4. **Adding** an endpoint or an optional field is safe. **Renaming or removing** a field, changing a type or a
   status code breaks clients: announce it in the PR title with `BREAKING` and update the clients in the same week.
5. Keep `x-release` on every operation. When a planned (R4) endpoint is built, remove its `x-status`.

## Conventions (summary — full text at the top of `openapi.yaml`)
- JSON in `camelCase`; enums are PascalCase strings; dates in UTC ISO 8601; ids are integers.
- Nullable fields are always sent as `null`, never omitted.
- Errors are RFC 9457 problem details; clients switch on `title` (for example `consent_required`).
- A record the caller may not see answers **404**, not 403.
- Children never sign in: the parent opens child mode on their own token.
- Uploads: attempt audio is WAV, PCM 16-bit, 16 kHz, mono, ≤ 5 MB; content images ≤ 2 MB.

## Releases
Build the API in this order. Each release is usable on its own.

| Release | Goal | When it is done |
|---|---|---|
| **R1** | Foundation and the first practice loop | A parent registers, adds a child, gives consent, the child takes the baseline assessment, and every attempt is judged or marked. |
| **R2** | Specialist and plans | A Specialist is verified, linked, reviews the suggested plan and the child practises daily sessions; progress and the adaptive log work. |
| **R3** | Engagement and content | Stories, games, Explore Alphabet, content review and the admin content tools. |
| **R4** | Planned | Password reset, notifications, linking code, licence upload, decision approval, agreement stats, admin permissions, video. |

## Endpoint index
### R1 — Foundation and the first practice loop (26 endpoints)

| Area | Method | Path | What it does | Who |
|---|---|---|---|---|
| System | `GET` | `/api/health` | Health check | Public |
| Auth | `POST` | `/api/auth/login` | Sign in | Public |
| Auth | `GET` | `/api/auth/me` | Current user | Any |
| Auth | `POST` | `/api/auth/register` | Register a parent or Specialist | Public |
| Account | `GET` | `/api/account` | My account | Any |
| Account | `PUT` | `/api/account` | Update my account | Any |
| Account | `POST` | `/api/account/password` | Change my password | Any |
| Children | `GET` | `/api/children` | List my children | Parent, Specialist |
| Children | `POST` | `/api/children` | Add a child | Parent |
| Children | `GET` | `/api/children/{childId}` | Get a child | Parent, Specialist |
| Children | `PUT` | `/api/children/{childId}` | Update a child | Parent |
| Children | `POST` | `/api/children/{childId}/guardians` | Link another guardian | Parent |
| Consents | `GET` | `/api/children/{childId}/consents` | Consent history | Parent |
| Consents | `POST` | `/api/children/{childId}/consents` | Grant consent | Parent |
| Consents | `POST` | `/api/children/{childId}/consents/{consentId}/revoke` | Revoke consent | Parent |
| Content | `GET` | `/api/content/files/{itemId}/{file}` | Content media file | Public |
| Content | `GET` | `/api/sounds` | Target sounds | Any |
| Assessments | `GET` | `/api/assessments/{assessmentId}` | Get an assessment | Parent, Specialist |
| Assessments | `POST` | `/api/assessments/{assessmentId}/complete` | Complete an assessment | Parent, Specialist |
| Assessments | `POST` | `/api/children/{childId}/assessments` | Start an assessment | Parent, Specialist |
| Assessments | `GET` | `/api/children/{childId}/assessments/current` | Current assessment | Parent, Specialist |
| Assessments | `GET` | `/api/children/{childId}/baseline-profile` | Baseline profile | Parent, Specialist |
| Attempts | `GET` | `/api/attempts/{attemptId}/audio` | Play an attempt recording | Parent, Specialist |
| Attempts | `POST` | `/api/attempts/{attemptId}/mark` | Mark an attempt | Parent, Specialist |
| Attempts | `GET` | `/api/children/{childId}/attempts` | A child's attempts | Parent, Specialist |
| Attempts | `POST` | `/api/children/{childId}/attempts` | Upload an attempt | Parent |

### R2 — Specialist and plans (25 endpoints)

| Area | Method | Path | What it does | Who |
|---|---|---|---|---|
| Specialist links | `POST` | `/api/children/{childId}/specialist-link` | Ask a Specialist to link | Parent |
| Specialist links | `POST` | `/api/children/{childId}/specialist-link/end` | End the link | Parent, Specialist |
| Specialist links | `GET` | `/api/specialist/link-requests` | Pending link requests | Specialist |
| Specialist links | `POST` | `/api/specialist/link-requests/{childId}/accept` | Accept a link request | Specialist |
| Specialist links | `POST` | `/api/specialist/link-requests/{childId}/decline` | Decline a link request | Specialist |
| Attempts | `GET` | `/api/specialist/attempts` | Review queue across my children | Specialist |
| Plans | `GET` | `/api/children/{childId}/plans` | A child's plans | Parent, Specialist |
| Plans | `POST` | `/api/children/{childId}/plans` | Build a plan by hand | Specialist |
| Plans | `GET` | `/api/plans/{planId}` | Get a plan | Parent, Specialist |
| Plans | `POST` | `/api/plans/{planId}/accept` | Accept a suggested plan | Specialist |
| Plans | `POST` | `/api/plans/{planId}/activate` | Activate a plan | Specialist |
| Plans | `PUT` | `/api/plans/{planId}/goals` | Edit a plan's goals | Specialist |
| Plans | `POST` | `/api/plans/{planId}/reject` | Reject a suggested plan | Specialist |
| Sessions | `GET` | `/api/children/{childId}/session/today` | Today's session | Parent |
| Sessions | `GET` | `/api/plans/{planId}/sessions` | A plan's sessions | Parent, Specialist |
| Sessions | `POST` | `/api/plans/{planId}/sessions` | Plan a session | Specialist |
| Sessions | `POST` | `/api/sessions/{sessionId}/complete` | Complete a session | Parent |
| Sessions | `POST` | `/api/sessions/{sessionId}/start` | Start a session | Parent |
| Progress | `GET` | `/api/children/{childId}/progress` | Child progress | Parent, Specialist |
| Adaptive | `GET` | `/api/plans/{planId}/decisions` | Adaptive decision log | Parent, Specialist |
| Admin · Users | `GET` | `/api/admin/specialists` | Specialists to verify | Admin |
| Admin · Users | `POST` | `/api/admin/specialists/{userId}/verify` | Verify a Specialist | Admin |
| Admin · Users | `GET` | `/api/admin/users` | Users | Admin |
| Admin · Users | `POST` | `/api/admin/users/{userId}/activate` | Activate a user | Admin |
| Admin · Users | `POST` | `/api/admin/users/{userId}/deactivate` | Deactivate a user | Admin |

### R3 — Engagement and content (29 endpoints)

| Area | Method | Path | What it does | Who |
|---|---|---|---|---|
| Content | `GET` | `/api/activities` | Activities | Any |
| Content | `GET` | `/api/activities/{activityId}` | Activity with items | Any |
| Content | `GET` | `/api/explore/letters` | Explore Alphabet | Any |
| Content | `GET` | `/api/games/memory` | Memory cards game | Any |
| Content | `GET` | `/api/games/puzzle` | Puzzle game | Any |
| Content | `GET` | `/api/stories` | Story library | Any |
| Content | `GET` | `/api/stories/{storyId}` | Story with scenes | Any |
| Content review | `POST` | `/api/specialist/content-items/{itemId}/review` | Review a content item | Specialist |
| Content review | `GET` | `/api/specialist/content-reviews` | Content waiting for review | Specialist |
| Admin · Content | `POST` | `/api/admin/activities` | Create an activity | Admin |
| Admin · Content | `DELETE` | `/api/admin/activities/{activityId}` | Delete an activity | Admin |
| Admin · Content | `PUT` | `/api/admin/activities/{activityId}` | Update an activity | Admin |
| Admin · Content | `GET` | `/api/admin/content-items` | Content items | Admin |
| Admin · Content | `POST` | `/api/admin/content-items` | Add a content item | Admin |
| Admin · Content | `GET` | `/api/admin/content-items/{itemId}` | Get a content item | Admin |
| Admin · Content | `PUT` | `/api/admin/content-items/{itemId}` | Update a content item | Admin |
| Admin · Content | `POST` | `/api/admin/content-items/{itemId}/audio` | Upload the model audio | Admin |
| Admin · Content | `POST` | `/api/admin/content-items/{itemId}/image` | Upload the item image | Admin |
| Admin · Content | `GET` | `/api/admin/sounds` | Sounds | Admin |
| Admin · Content | `POST` | `/api/admin/sounds` | Add a sound | Admin |
| Admin · Content | `GET` | `/api/admin/sounds/{soundId}` | Get a sound | Admin |
| Admin · Content | `PUT` | `/api/admin/sounds/{soundId}` | Update a sound | Admin |
| Admin · Content | `PUT` | `/api/admin/sounds/{soundId}/cues` | Replace guidance cues | Admin |
| Admin · Content | `POST` | `/api/admin/stories` | Create a story | Admin |
| Admin · Content | `DELETE` | `/api/admin/stories/{storyId}` | Delete a story | Admin |
| Admin · Content | `GET` | `/api/admin/stories/{storyId}` | Get a story for editing | Admin |
| Admin · Content | `PUT` | `/api/admin/stories/{storyId}` | Update a story | Admin |
| Admin · Insights | `GET` | `/api/admin/adaptive-rules` | Adaptive rules (read-only) | Admin |
| Admin · Insights | `GET` | `/api/admin/overview` | Dashboard numbers | Admin |

### R4 — Planned (17 endpoints)

| Area | Method | Path | What it does | Who |
|---|---|---|---|---|
| Auth | `POST` | `/api/auth/forgot-password` | Request a password reset email | Public |
| Auth | `POST` | `/api/auth/reset-password` | Set a new password with a reset token | Public |
| Account | `POST` | `/api/account/license` | Upload my licence document | Specialist |
| Specialist links | `GET` | `/api/specialist/link-code` | My linking code | Specialist |
| Specialist links | `POST` | `/api/specialist/link-code/regenerate` | Regenerate my linking code | Specialist |
| Progress | `GET` | `/api/children/{childId}/agreement` | AI vs manual agreement | Specialist |
| Adaptive | `POST` | `/api/adaptive-decisions/{decisionId}/decide` | Approve or decline a pending decision | Specialist |
| Admin · Users | `GET` | `/api/admin/users/{userId}/permissions` | Admin permissions | Admin |
| Admin · Users | `PUT` | `/api/admin/users/{userId}/permissions` | Set admin permissions | Admin |
| Notifications | `GET` | `/api/notifications` | My notifications | Parent, Specialist |
| Notifications | `GET` | `/api/notifications/preferences` | Reminder preferences | Parent, Specialist |
| Notifications | `PUT` | `/api/notifications/preferences` | Update reminder preferences | Parent, Specialist |
| Notifications | `POST` | `/api/notifications/read-all` | Mark all as read | Parent, Specialist |
| Notifications | `POST` | `/api/notifications/{notificationId}/read` | Mark as read | Parent, Specialist |
| Video consultations | `GET` | `/api/video-sessions` | My video sessions | Parent, Specialist |
| Video consultations | `POST` | `/api/video-sessions` | Book a video session | Specialist |
| Video consultations | `POST` | `/api/video-sessions/{videoSessionId}/cancel` | Cancel a video session | Parent, Specialist |

## Differences from the hackathon API
The hackathon build (`liplip-hackathon`) is a reference only. This contract keeps all its endpoints and paths, and:
- Uses consistent path parameter names (`{planId}`, `{storyId}`, `{activityId}`, `{itemId}`, `{soundId}`).
- Adds fields the screens need: `Child.hasPracticeConsent`, `Attempt.childId` and `childName`, `Session.origin`,
  `AdaptiveDecision.planId` and `status`, `SpecialistLinkRequest.requestedAt`, `ContentReviewRequest.note`,
  `AdaptiveRule.needsSpecialistApproval`.
- Turns free-text values into enums: `ActivityType` and `GameTemplate` (proposed values — confirm before R3).
- Adds `GET /api/specialist/attempts` (review queue across children, R2), `GET /api/admin/stories/{storyId}` and
  `DELETE /api/admin/activities/{activityId}` (R3).
- Adds every «قريباً» feature from the design as an R4 endpoint so the clients know its shape in advance.
- Leaves out the development-only `/api/dev/speech` endpoint; speech evaluation now goes through `ai-service.yaml`.

## Schema changes this contract needs
Most fields map straight to the relational schema (revision 3). These do not exist yet; add them when the release starts:

| Release | Change | Used by |
|---|---|---|
| R3 | `CONTENT_REVIEW.Note nvarchar(500) NULL` | `ContentReviewRequest.note` |
| R4 | `ADAPTIVE_DECISION.Status nvarchar(20)` (Applied, PendingApproval, Declined) | decision approval (D41) |
| R4 | `SPECIALIST.LicenseDocumentURL nvarchar(2048) NULL` | licence upload (D44) |
| R4 | `SPECIALIST.LinkCode nvarchar(12) UNIQUE NULL` | linking code (D34) |
| R4 | `PASSWORD_RESET` table (token hash, user, expiry, used) | forgot password (FR-09) |
| R4 | `NOTIFICATION` and notification-preference tables | notifications (FR-44) |

Derived fields need no column: `Child.hasPracticeConsent`, `Child.ageYears/ageMonths`, `Attempt.childName`,
`AdaptiveDecision.status` (until R4).
