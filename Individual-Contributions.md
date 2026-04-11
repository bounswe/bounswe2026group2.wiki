# Individual Contributions — MVP Milestone

---

## Akif Emre Biçen (Frontend)

**Responsibilities:**

**Main Contributions:**

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #]: 
- [Issue #]: 

Non-Code-Related:
- [Issue #]: 

**Pull Requests:**
- [PR #]: 

**Additional Information:**

---

## Furkan Kaan Biçer (Backend, DevOps)

**Responsibilities:**

**Main Contributions:**

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #]: 
- [Issue #]: 

Non-Code-Related:
- [Issue #]: 

**Pull Requests:**
- [PR #]: 

**Additional Information:**

---

## Beyza Nur Deniz (Backend)

## Responsibilities
- Helped establish the backend core data model and migration layer for `users`, `stories`, and `media_files`.
- Registered newly added DB models in Alembic so migrations could discover them.
- Implemented story detail and media response mapping so story detail responses expose public media URLs.
- Added and adjusted tests for story detail and media upload behavior.

## Main Contributions
- Created the initial backend schema for core entities with constraints and indexes in [20260402_0001_create_core_schema.py](./bounswe2026group2/backend/alembic/versions/20260402_0001_create_core_schema.py)
- Added ORM/database model files for user, story, and media entities under `backend/app/db/`
- Added media URL exposure in story detail/media mappings in [story_service.py](./bounswe2026group2/backend/app/services/story_service.py)

## Significant Issues (Top 3 per category)

### Code-Related
- [#96](https://github.com/bounswe/bounswe2026group2/issues/96): Designed the initial `User` table schema, including core fields, constraints, and extensibility for authentication and profile management.
- [#99](https://github.com/bounswe/bounswe2026group2/issues/99): Designed the initial `Story` table schema, including relationships, metadata fields, and support for future story features.
- [#178](https://github.com/bounswe/bounswe2026group2/issues/178): Exposed `media_url` in story detail responses so the frontend could directly render media files.

### Non-Code-Related
- [#14](https://github.com/bounswe/bounswe2026group2/issues/14): Set up and organized customer meetings to gather requirements, expectations, and project constraints.
- [#22](https://github.com/bounswe/bounswe2026group2/issues/22): Helped create the scenario for a mobile user who wants to upload a post.
- [#35](https://github.com/bounswe/bounswe2026group2/issues/35): Helped create the use case diagram for Scenario 2.

## Pull Requests
- [PR #155]: Initial core DB schema work for user/story/media tables and Alembic integration
- [PR #179]: Exposed media URLs in story detail responses and added related tests
  - Story detail API test verifying that attached media metadata and public media URLs are returned - [test_story_api.py](./bounswe2026group2/backend/tests/api/test_story_api.py)
  - Unit test verifying service-level story detail mapping with media file serialization - [test_story_service.py](./bounswe2026group2/backend/tests/unit/test_story_service.py)
- [PR #183]: Reverted PR #179 - reverted the media URL exposure change
- [PR #184]: Reintroduced the story media URL work
  - Story detail API test verifying that attached media metadata and public media URLs are returned - [test_story_api.py](./bounswe2026group2/backend/tests/api/test_story_api.py)
  - Unit test verifying service-level story detail mapping with media file serialization - [test_story_service.py](./bounswe2026group2/backend/tests/unit/test_story_service.py)
- [PR #185]: Reverted the previous revert - restored the media URL feature path
  - Media upload API test verifying that the upload response includes generated `media_url` - [test_story_api.py](./bounswe2026group2/backend/tests/api/test_story_api.py)

## Additional Information
- Contributed to both backend development and project documentation.
- Helped improve project coordination through issue and meeting note templates.
- Supported design and planning with diagrams and scenario documentation.
- Took part in integration and stabilization work for media-related backend features.
- Served as the team communicator, coordinating communication and organizing meetings.

## İbrahim İlter (Frontend)

**Responsibilities:**

**Main Contributions:**

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #]: 
- [Issue #]: 

Non-Code-Related:
- [Issue #]: 

**Pull Requests:**
- [PR #]: 

**Additional Information:**

---

## Muhammed Efe Özavcı (Backend)

**Responsibilities:**

**Main Contributions:**

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #]: 
- [Issue #]: 

Non-Code-Related:
- [Issue #]: 

**Pull Requests:**
- [PR #]: 

**Additional Information:**

---

## Muhammed Mustafa Öztürkmen (Backend, DevOps)

**Responsibilities:**

**Main Contributions:**

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #]: 
- [Issue #]: 

Non-Code-Related:
- [Issue #]: 

**Pull Requests:**
- [PR #]: 

**Additional Information:**

---

## Enes Hamza Üstün (Frontend)

**Responsibilities:**

**Main Contributions:**

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #]: 
- [Issue #]: 

Non-Code-Related:
- [Issue #]: 

**Pull Requests:**
- [PR #]: 

**Additional Information:**

---

## Alper Vural (Frontend)

  **Responsibilities:**
  - Frontend development — static HTML/CSS/JS pages
  - Backend API integration across the app (auth, map, story create/detail, search)
  - Mobile (Capacitor/Android) packaging

  **Main Contributions:**
  - Wired the frontend auth flow (login/register/forgot-password) to the backend API with client-side password strength
  validation
  - Integrated the story API into the existing map page so stories render as markers, with bounded fetching on map
  pan/zoom and a popup cover image fix
  - Implemented the story creation page end-to-end (form, map picker, ISO-date submission) against the backend API
  - Built the story detail page and cleaned up placeholder buttons/mock comments
  - Added a search page with backend API integration and media fetching
  - Set up Capacitor Android so the web frontend can be packaged as an APK
  - Pointed the frontend to the deployed backend and fixed the Dockerfile to include `search.html`

  **Significant Issues (Top 3 per category):**

  Code-Related:
  - [Issue #114]: Implement Story Detail Page & API Integration
  - [Issue #189]: Integrate search API to map.html
  - [Issue #105]: Implement Story Creation UI & API Integration

  Non-Code-Related:
  - [Issue #45]: Sequence Diagram for Basic User liking a post
  - [Issue #101]: Initialize Project Routing, Base Theme, and Core Layout
  - [Issue #30]: Re-structuring the Requirements wiki page

  **Pull Requests:**
  - [PR #171]: Frontend auth (login/register integration + password strength)
  - [PR #172]: Remove page mocks, add forgot-password page, clean up account menu
  - [PR #180]: Wire story creation page to backend API
  - [PR #181]: Story map API integration (bounded fetch, live data, popup image fix)
  - [PR #191]: Capacitor Android setup for mobile APK builds
  - [PR #192]: Search page with API integration and media fetching
  - [PR #64]: Stub-app button (Lab 2 — Ankara weather fetch)

  **Additional Information:** The interactive map itself (#93) was implemented by a teammate; contributions on that
  surface were limited to wiring live story data into it and making it mobile-friendly.
