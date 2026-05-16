# Individual Contributions — Final Milestone

---

## Akif Emre Biçen (Frontend)


## Furkan Kaan Biçer (Backend, DevOps)


## Beyza Nur Deniz (Backend)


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

 