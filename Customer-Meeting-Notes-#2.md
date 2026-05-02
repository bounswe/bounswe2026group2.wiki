# Customer Meeting 2

**Date:** April 30, 2026

**Time:** 12:20 PM – 12:50 PM

**Participants:**
* Akif Emre Biçen
* Furkan Kaan Biçer
* Beyza Nur Deniz
* Muhammed Efe Özavcı
* Muhammed Mustafa Öztürkmen
* İbrahim İlter
* Enes Hamza Üstün
* Alper Vural

---

## 1. Agenda
1. Receive feedback regarding the MVP presentation.
2. Identify specific areas of the application requiring improvement.
3. Clarify the implementation strategy for route stories.

---

## 2. Key Discussion Points
* The inclusion of a story counter on the map page received positive feedback from the client.
* It was noted that the APK is currently missing from the release, this needs to be addressed.
* The `stub_app` directory is no longer needed and should be removed from the repository to maintain cleanliness.
* A technical issue was identified where the application fails to build/compose if `localrun.sh` is bypassed, specifically due to a missing `.env` file error.
* The system needs the capability to distinguish between different types of locations (e.g., parks, slums, paths). 
* Paths should be represented visually on the map rather than being indicated solely by pins.
* The current search bar does not work if the exact case is not given.
* Search capabilities should be expanded to cover both story keywords and specific locations.
* Further work is required to establish a clear visual or functional distinction between standard "pinned" stories and "route" stories.
* For future presentations, the team should adopt a user-centric narrative (showing how a person uses the app) rather than delivering a technical user manual or guide.

---

## 3. Action Items & Decisions
* Remove `stub_app` directory from the main branch.
* Ensure the APK is included in the upcoming release.
* Fix the `.env` file dependency to allow manual composition without `localrun.sh`.
* Implement case-insensitive search and keyword/location filtering.
* Develop a UI/UX logic to differentiate routes from pins.

