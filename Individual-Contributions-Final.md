# Individual Contributions — Final Milestone

---

## Akif Emre Biçen (Frontend)


## Furkan Kaan Biçer (Backend, DevOps)


## Beyza Nur Deniz (Backend)

**Responsibilities (Final Milestone):**
- Backend ownership for post-MVP interaction and engagement features, including likes, comments, bookmarks, and notification triggers.
- Backend development for final-milestone profile, dashboard, and transcription-related workflows.
- Test implementation and stabilization for backend APIs and selected UAT flows related to dashboard and transcription review.
- Team communication, documentation, and milestone coordination tasks, including meeting note-taking and demo preparation support.

**Main Contributions (Final Milestone):**
1. **Core Story Interaction APIs**: Implemented backend like/unlike, comment, and bookmark APIs together with database migrations, router/service logic, and automated test coverage.
2. **Notification Triggers for Story Interactions**: Added notification creation logic for interaction events and fixed notification persistence after comment deletion.
3. **Audio Transcription Pipeline and Review Flow**: Built the backend transcription pipeline for uploaded story media, then extended it with a transcription preview endpoint and optional transcript submission support for story-audio uploads.
4. **User Dashboard and Edit-Profile Backend**: Implemented authenticated dashboard APIs, optimized engagement statistics queries, and added backend support for profile fields and edit-profile flows.
5. **Testing and Release Validation**: Added backend API, unit, and integration tests for the delivered backend features and contributed UAT scenarios for dashboard and transcription-review related flows.

**Significant Issues (Top 3 per category):**

**Code-Related:**
- Story interaction backend delivery: [PR #254](https://github.com/bounswe/bounswe2026group2/pull/254), [PR #255](https://github.com/bounswe/bounswe2026group2/pull/255), [PR #256](https://github.com/bounswe/bounswe2026group2/pull/256) — *Implemented the backend APIs for likes, comments, and bookmarks together with migrations and automated tests.*
- Audio transcription workflow: [PR #298](https://github.com/bounswe/bounswe2026group2/pull/298), [PR #317](https://github.com/bounswe/bounswe2026group2/pull/317) — *Delivered the story-audio transcription pipeline and then added preview/review support before publishing.*
- Dashboard and profile backend: [PR #299](https://github.com/bounswe/bounswe2026group2/pull/299), [PR #314](https://github.com/bounswe/bounswe2026group2/pull/314) — *Implemented authenticated dashboard summary APIs and backend edit-profile support with new user profile fields.*

**Non-Code-Related:**
- Meeting documentation: [Weekly Meeting 1](https://github.com/bounswe/bounswe2026group2/wiki/Weekly-Meeting-1), [Weekly Meeting 3](https://github.com/bounswe/bounswe2026group2/wiki/Weekly-Meeting-3), [Weekly Meeting 5](https://github.com/bounswe/bounswe2026group2/wiki/Weekly-Meeting-5) — *Served as note-taker and documented weekly progress, decisions, and action items.*
- Team communication and stakeholder alignment: [Customer Meeting 1](https://github.com/bounswe/bounswe2026group2/wiki/Customer-Meeting-Notes-%231), [Customer Meeting 2](https://github.com/bounswe/bounswe2026group2/wiki/Customer-Meeting-Notes-%232) — *Acted as team communicator and helped keep stakeholder-facing expectations and internal execution aligned.*
- Demo preparation and delivery: [Milestone Review Meeting](https://github.com/bounswe/bounswe2026group2/wiki/Milestone-Review-Meeting-(05%E2%80%9004%E2%80%902026)) — *Presented in the first demo and prepared user-story-driven demo scenarios for the later demo plan.*

**Pull Requests:**
- [PR #254](https://github.com/bounswe/bounswe2026group2/pull/254): Story like / unlike backend API.
- [PR #255](https://github.com/bounswe/bounswe2026group2/pull/255): Story comment backend API.
- [PR #256](https://github.com/bounswe/bounswe2026group2/pull/256): Story bookmark / save backend API.
- [PR #259](https://github.com/bounswe/bounswe2026group2/pull/259): Notification triggers for story interactions.
- [PR #298](https://github.com/bounswe/bounswe2026group2/pull/298): Audio transcription pipeline for uploaded story media.
- [PR #299](https://github.com/bounswe/bounswe2026group2/pull/299): Authenticated user dashboard APIs.
- [PR #314](https://github.com/bounswe/bounswe2026group2/pull/314): Backend edit-profile functionality and user profile fields.
- [PR #317](https://github.com/bounswe/bounswe2026group2/pull/317): Backend transcription preview endpoint for story audio.
- [PR #372](https://github.com/bounswe/bounswe2026group2/pull/372): Playwright UAT for the audio transcription review flow.

**Conflict Resolution:**
- Most conflicts I experienced were caused by fast-moving backend contracts around stories, profile fields, and transcription-related flows. I resolved these conflicts by rebasing frequently, updating schema/router/service layers together, and aligning the affected tests before merging. In practice, this helped prevent mismatches between migrations, API responses, and frontend expectations.

**AI Transparency & Documentation:**
- At the beginning of the term, I mainly used Antigravity as an AI coding assistant. In the later part of the term, I switched to Codex and used it mostly for debugging, review support, implementation assistance, and workflow acceleration.
- I used these tools to speed up iteration, inspect edge cases, and refine implementations, but I still validated the final code and test behavior manually.
- AI documentation / prompt log: 

**Individual Testing Efforts:**
- **Backend API and integration testing for story interactions:**
  - [`backend/tests/integration/test_story_like_flow.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/integration/test_story_like_flow.py)
  - [`backend/tests/integration/test_story_comment_flow.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/integration/test_story_comment_flow.py)
  - [`backend/tests/integration/test_story_save_flow.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/integration/test_story_save_flow.py)
- **Backend testing for notifications:**
  - [`backend/tests/integration/test_story_notification_flow.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/integration/test_story_notification_flow.py)
- **Backend testing for dashboard APIs:**
  - [`backend/tests/api/test_user_dashboard_api.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/api/test_user_dashboard_api.py)
- **Backend testing for transcription preview and transcription service behavior:**
  - [`backend/tests/api/test_transcription_api.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/api/test_transcription_api.py)
  - [`backend/tests/unit/test_transcription_service.py`](https://github.com/bounswe/bounswe2026group2/blob/main/backend/tests/unit/test_transcription_service.py)
- **Web UAT contributions:**
  - [`frontend/tests/uat/media.spec.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/tests/uat/media.spec.js) — audio transcription review UAT flow
  - [`frontend/tests/uat/dashboard.spec.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/tests/uat/dashboard.spec.js) — dashboard-related UAT work and stabilization

**Additional Information:**
- I served as the **team communicator** during the project.
- I was a **presenter in the first demo**.
- I prepared **user-story-driven demo scenarios** for the second demo plan.
- I was the **note-taker** for Weekly Meetings 1, 3, and 5.
- I also contributed to several **lab reports** and documentation tasks during the term.
- My work in the final milestone was concentrated on backend feature completeness, test coverage, and making the release behavior reliable for evaluation.


## İbrahim İlter (Frontend)


## Muhammed Efe Özavcı (Backend)


## Muhammed Mustafa Öztürkmen (Backend, DevOps)


## Enes Hamza Üstün (Frontend)

**Responsibilities (Final Milestone):**
- Frontend integration of high-priority user flows (profile/edit-profile, interactions, transcription).
- UAT/E2E stabilization for release readiness (Playwright/Appium + CI compatibility).
- Final UI/UX pass on map/story/profile surfaces for demo and grading reliability.

**Main Contributions (Final Milestone):**
1. **Profile & Edit Profile Full Backend Integration**: Removed remaining mock behavior, connected profile/edit-profile pages to live APIs, synchronized password/avatar/bio/location flows, and added/updated unit tests for profile update paths.
2. **Story Interaction Completion (Likes/Comments + View Counts)**: Finalized frontend-to-backend wiring for likes/comments and connected view-count behavior to backend-supported flows, including test updates.
3. **Transcription Workflow Delivery**: Implemented transcription-related UI in story flows and connected transcription editing/review behavior to backend-compatible paths.
4. **Release Stabilization via UAT/CI and UI Pass**: Wrote and refactored dashboard UAT tests (web + optional mobile), fixed base-URL/CI reliability issues, and polished final UX details (date picker behavior, map popup/sidebar/spiderfy, auth-state navigation visibility).

**Significant Issues (Top 3 per category):**

**Code-Related:**
- [Issue #226](https://github.com/bounswe/bounswe2026group2/issues/226): Implement Comment UI - *Implemented and integrated the comment UI flow on story detail pages, then aligned it with backend-connected behavior and related tests.*
- [Issue #245](https://github.com/bounswe/bounswe2026group2/issues/245): Frontend: User Dashboard Page - *Contributed dashboard/profile integration work including view-related UI/data handling and validation.*
- [Issue #244](https://github.com/bounswe/bounswe2026group2/issues/244): Frontend: Audio Transcription Review UI - *Implemented/refined frontend transcription review flow and connected it to backend-compatible behavior.*

**Non-Code-Related:**
- [Issue #248](https://github.com/bounswe/bounswe2026group2/issues/248): Frontend: UI/UX Final Pass - *Contributed final milestone polish and consistency improvements across core user journeys.*
- [Issue #276](https://github.com/bounswe/bounswe2026group2/issues/276): Write Acceptance Test Scenario: TC_DASH_1 — User Dashboard View Count - *Aligned implementation and verification flow with acceptance criteria for final QA readiness.*
- [Issue #278](https://github.com/bounswe/bounswe2026group2/issues/278): Create Customer Meeting notes 2 - *Contributed to stakeholder communication and milestone alignment by documenting customer meeting outcomes and action items for the team.*

**Pull Requests:**
- [PR #336](https://github.com/bounswe/bounswe2026group2/pull/336): Feat/audio review UI - *Connected story creation transcription review UI to the backend preview endpoint, improved retry/error handling, and stabilized transcript flow UX.*
- [PR #353](https://github.com/bounswe/bounswe2026group2/pull/353): feat: add story view count — increment on detail fetch, expose on API and user stats - *Completed end-to-end view-count integration.*
- [PR #263](https://github.com/bounswe/bounswe2026group2/pull/263): Feat/comment UI - *Implemented the comment interface on story detail pages and established the frontend structure later used for backend-connected interaction flows.*
- [PR #319](https://github.com/bounswe/bounswe2026group2/pull/319): Feat/connect edit profile to backend - *Completed profile/edit-profile API wiring and related frontend validation/testing.*

**Conflict Resolution**
- Our main conflicts came from working asynchronously. Sometimes, I would finish a frontend feature before the backend team had created the endpoint for it. To keep working, I had to use mock data and bypass the missing endpoint errors. Once the backend team provided the endpoints, I connected them, but this often caused new bugs. To fix these issues quickly, we stayed in constant communication.

**AI Transparency & Documentation**
- At the start of the term i mainly used Antigravity for coding and Gemini for brainstorming. At the 10th week changed to Cursor. It became my  main tool for both design generations and coding the features. Other than debugging, i did not write much code. I could not find my chat histories in antigravity and gemini, however, i added my plans that are created with Cursor and chat histories in this [link](https://github.com/bounswe/bounswe2026group2/wiki/AI-Documentation-%E2%80%90-Enes-Hamza-%C3%9Cst%C3%BCn).

**Individual Testing Efforts:**

I contributed to testing mainly on the **frontend and UAT side**, focusing on making core user flows reliable for final milestone delivery.

- **UAT (Playwright/Web):**
  - Implemented and refined `TC_DASH_1` dashboard scenario in [`frontend/tests/uat/dashboard.spec.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/tests/uat/dashboard.spec.js).
  - Improved test robustness by adjusting base URL handling for local/CI environments and reducing flaky behavior.(Still it does not work on the github actions because this test required having two sessions and initial data which made the test so complex for local machine so it is tested on the dev deployment) 
  - Aligned test behavior with final acceptance expectations for profile view-count/dashboard-related flows.

- **Mobile E2E Support (Appium):**
  - Added/updated mobile dashboard coverage in [`frontend/tests/mobile-e2e/specs/dashboard.spec.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/tests/mobile-e2e/specs/dashboard.spec.js).
  - Helped keep web and mobile validation paths consistent for the same milestone criteria.

- **Frontend Unit Testing:**
  - Added and updated unit tests for key integrated modules:
    - [`frontend/profile.test.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/profile.test.js)
    - [`frontend/edit-profile.test.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/edit-profile.test.js)
    - [`frontend/likes.test.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/likes.test.js)
    - [`frontend/comments.test.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/comments.test.js)
    - [`frontend/story-transcript.test.js`](https://github.com/bounswe/bounswe2026group2/blob/main/frontend/story-transcript.test.js)
  - Ensured API integration changes in profile/edit-profile, likes/comments, and transcription flows were covered by regression checks.

- **Overall Testing Impact:**
  - My testing work focused on **end-to-end confidence** for high-visibility user journeys: dashboard/profile behavior, story interaction (like/comment), and transcription review flow.   

**Additional Information:**
In the final milestone, I focused on **integration completion and stability**: closing frontend-backend gaps, improving UAT reliability under CI, and ensuring that core user journeys (profile management, story interaction, transcription, and dashboard checks) worked consistently for final evaluation.



## Alper Vural (Frontend)

**Responsibilities:**
- Frontend development for new post-MVP features (audio/video recording, badges & public profile, story timeline, Google OAuth UI)
- End-to-end test infrastructure: Playwright UATs on web and Appium/WebdriverIO mobile E2E skeleton
- Mobile (Capacitor/Android) packaging and mobile-specific UI fixes
- Frontend release engineering for the Final Milestone (final UI/UX pass, `dev → main` release merge)

**Main Contributions:**
- Implemented the in-browser audio/video recording interface on the story creation page, including camera capture controls and unit-tested recording helpers ([PR #267](https://github.com/bounswe/bounswe2026group2/pull/267)).
- Built the story timeline page (chronological nearby-stories view with radius and date filters) and added clustered story markers + timeline links on the map and story detail pages ([PR #352](https://github.com/bounswe/bounswe2026group2/pull/352)).
- Implemented the badges system on the frontend: badge assets on profile pages, post-publish badge unlock popup, and wired backend awarding (also corrected the badge rule type so awards return correctly) ([PR #355](https://github.com/bounswe/bounswe2026group2/pull/355)).
- Completed the Google OAuth frontend handoff: Google-branded sign-in buttons on `index.html` / `register.html`, OAuth callback page that stores the returned JWT and redirects to the map, plus unit tests for the button and callback ([PR #341](https://github.com/bounswe/bounswe2026group2/pull/341)).
- Set up the mobile end-to-end test stack (Appium + WebdriverIO) with config, helpers, smoke test, and Lab 9 placeholder specs, and excluded it from the Jest run ([PR #329](https://github.com/bounswe/bounswe2026group2/pull/329)).
- Authored the first badge user acceptance test (TC_BADGE_1) in Playwright covering award, profile display, and no-duplicate-award on a second story; also fixed a duplicate Alembic revision that was blocking backend startup ([PR #366](https://github.com/bounswe/bounswe2026group2/pull/366)).
- Migrated UAT and mobile E2E date inputs to the native `yyyy-mm-dd` format after the date field switched to `type="date"` ([PR #385](https://github.com/bounswe/bounswe2026group2/pull/385)).
- Performed the final `dev → main` release merge for the Final Milestone ([PR #391](https://github.com/bounswe/bounswe2026group2/pull/391)).

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #301](https://github.com/bounswe/bounswe2026group2/issues/301): Frontend: Timeline View UI — chronological story list for a location (closed by PR #352).
- [Issue #246](https://github.com/bounswe/bounswe2026group2/issues/246): Frontend: Badges on Profile Page (closed by PR #355).
- [Issue #265](https://github.com/bounswe/bounswe2026group2/issues/265): Implement Recording Interface — audio/video capture on story creation (closed by PR #267).

Non-Code-Related:
- [Issue #318](https://github.com/bounswe/bounswe2026group2/issues/318): Testing — Define Mobile E2E / Appium Plan and Template (closed by PR #329).
- [Issue #277](https://github.com/bounswe/bounswe2026group2/issues/277): Write Acceptance Test Scenario TC_BADGE_1 — First Post Badge Awarded.
- [Issue #269](https://github.com/bounswe/bounswe2026group2/issues/269): Prepare Lab 9 Acceptance Test Cases.

**Pull Requests:**
- [PR #267](https://github.com/bounswe/bounswe2026group2/pull/267): Recording interface (audio/video capture controls, recording helpers, unit tests).
- [PR #329](https://github.com/bounswe/bounswe2026group2/pull/329): Mobile Appium E2E skeleton (WebdriverIO config, helpers, smoke/Lab 9 placeholders, README).
- [PR #341](https://github.com/bounswe/bounswe2026group2/pull/341): Google OAuth frontend handoff (Google-branded buttons, OAuth callback page, JWT storage, unit tests).
- [PR #352](https://github.com/bounswe/bounswe2026group2/pull/352): Story timeline frontend with clustered map markers and timeline page (radius + date filters).
- [PR #355](https://github.com/bounswe/bounswe2026group2/pull/355): Badges and public profile UI (profile badges, post-publish unlock popup, badge rule type fix).
- [PR #366](https://github.com/bounswe/bounswe2026group2/pull/366): First badge Playwright UAT (TC_BADGE_1); also fixed a duplicate Alembic revision blocking backend startup. Conflict resolution: rebased a local-only branch onto `dev` and brought the migration fix forward so the UAT could actually run in CI.
- [PR #381](https://github.com/bounswe/bounswe2026group2/pull/381): Mobile badge Appium test (closed in favor of the consolidated date-format fix below).
- [PR #385](https://github.com/bounswe/bounswe2026group2/pull/385): Fix UAT and mobile E2E date input format after `#date-single` switched to native `type="date"` (closes #383).
- [PR #391](https://github.com/bounswe/bounswe2026group2/pull/391): `dev → main` release merge for the Final Milestone.

**AI Transparency & Documentation:**

1. **Tool summary:**
   1. **OpenAI Codex (CLI)** — used as the primary coding assistant for the recording interface, badge UI, story timeline, OAuth handoff, and Playwright/Appium test scaffolding.
2. **Prompts:** [Alper Vural Prompt Log](https://github.com/bounswe/bounswe2026group2/wiki/AI%E2%80%90Prompts%E2%80%90Alper%E2%80%90Vural)

**Individual Testing Efforts:**

1. **Recording helpers unit tests** (`frontend/recording.test.js`, commit [0617f0b](https://github.com/bounswe/bounswe2026group2/commit/0617f0b)): Jest tests for the recording helper module that backs the camera/mic capture controls.
2. **Profile page unit tests** (`frontend/profile.test.js`, PR #355): Jest tests covering badge rendering on the profile page.
3. **Google OAuth frontend unit tests** (`frontend/oauth-button.test.js`, `frontend/oauth-callback.test.js`, PR #341): unit tests for the Google sign-in button wiring and for the OAuth callback page (token storage, redirect, error handling — see commit [c205dbb](https://github.com/bounswe/bounswe2026group2/commit/c205dbb) and [7e9c6b3](https://github.com/bounswe/bounswe2026group2/commit/7e9c6b3)).
4. **Mobile E2E skeleton** (`frontend/tests/mobile-e2e/`, PR #329): Appium + WebdriverIO smoke spec and Lab 9 placeholder specs, with helpers and a documented local APK/emulator/Appium setup.
5. **TC_BADGE_1 Playwright UAT** (`frontend/tests/uat/badge.spec.js`, PR #366): end-to-end acceptance test for first-post badge awarding, profile display, and no-duplicate-award.
6. **TC_BADGE_1 Appium mobile E2E** (`frontend/tests/mobile-e2e/specs/tc-badge-1.spec.js`, PR #381 / PR #385): mobile counterpart of the badge UAT.
7. **E2E date-format fix** (commits [cff2cb0](https://github.com/bounswe/bounswe2026group2/commit/cff2cb0), [a77be54](https://github.com/bounswe/bounswe2026group2/commit/a77be54), PR #385): updated UAT and mobile E2E suites to use `yyyy-mm-dd` after the date field became a native date picker, unblocking TC_BADGE_1 and TC_STORY_5.

**Additional Information:**
- Frontend final UI/UX pass ([Issue #248](https://github.com/bounswe/bounswe2026group2/issues/248)): map cluster click behavior fix, Capacitor asset bundling, and miscellaneous polish across map/story pages.
- Reported and tracked the microphone-stays-active bug ([Issue #338](https://github.com/bounswe/bounswe2026group2/issues/338)) discovered while integrating the recording interface.
- **Code review:** reviewed 17 post-MVP pull requests across the team — covering frontend feature PRs (likes, comments, edit profile, saved/near-me stories, audio review UI, multi-location story, anonymous sharing, tagging UI, reporting UI, UI/UX enhancements, mobile fixes) and backend / testing PRs (Playwright UAT skeleton, `/stories/timeline` endpoint, query optimization, TC_DASH_1). Reviewed PRs: #258, #263, #266, #268, #292, #319, #333, #336, #349, #354, #361, #370, #373, #374, #377, #395, #396.
- **Documentation & demo (post-MVP):**
  - Acted as **note-taker** for [Weekly Meeting 11](https://github.com/bounswe/bounswe2026group2/wiki/Weekly-Meeting-11) (2026-05-02), the meeting that defined the Final Milestone testing strategy (Selenium/Appium templates) and delegated the timeline feature design to the frontend team — delivered as PR #352.
  - Contributed to **Section 2 — Acceptance Testing Strategy** of [Lab 9 Report (30-04-2026)](https://github.com/bounswe/bounswe2026group2/wiki/Lab-9-Report-(30%E2%80%9004%E2%80%902026)), alongside writing the TC_BADGE_1 acceptance test scenario.
  - Assigned as a **presenter** for the final demo per the [Final Demo Plan](https://github.com/bounswe/bounswe2026group2/wiki/Final-Demo-Plan).


 