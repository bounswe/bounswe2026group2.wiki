# Weekly Meeting Notes – Week 12

**Date:** 09-05-2026
**Place:** Google Meet
**Participants:**
- [x] Akif Emre Biçen
- [x] Furkan Kaan Biçer
- [x] Beyza Nur Deniz
- [x] İbrahim İlter
- [x] Muhammed Efe Özavcı
- [x] Muhammed Mustafa Öztürkmen
- [x] Enes Hamza Üstün
- [ ] Alper Vural

**Note Taker:** Furkan Kaan Biçer

---

## 1. Agenda

- Review preparation plan for the final presentation on May 14
- Go over the final presentation script and speaker responsibilities
- Discuss missing automation issues for E2E testing
- Check whether frontend tests are included in the CI/CD pipeline
- Identify missing issues based on current requirements
- Identify completed frontend tasks that still need tests
- Discuss known guest-mode loading bug
- Define issue closure deadline and final review schedule
- Plan pre-presentation rehearsals and recordings

---

## 2. Key Points Discussed

**Final Presentation Preparation**
- The final presentation will take place on May 14
- The presentation script was reviewed during the meeting
- Presentation responsibilities were distributed among team members
- Speakers were assigned for the relevant parts of the final presentation

**E2E Testing and Automation Issues**
- Automation issues for end-to-end tests have not been opened yet
- These issues need to be created so that E2E testing work can be tracked properly
- Mustafa will be responsible for opening the necessary automation-related issues

**Frontend Tests and CI/CD Pipeline**
- It needs to be checked whether frontend tests are currently included in the CI/CD pipeline
- If frontend tests are not included, the related YAML configuration files must be updated
- Mustafa will check the current pipeline configuration and make the required updates if necessary

**Missing Requirement-Based Issues**
- There may still be requirements that do not have corresponding issues
- Existing requirements will be reviewed to detect any missing issues
- Furkan will be responsible for identifying missing requirement-based issues and creating them

**Frontend Tasks Without Tests**
- Some frontend tasks may have been completed without their tests being written
- These tasks need to be identified
- Corresponding test-related issues should be opened
- Enes Hamza will be responsible for checking completed frontend work and creating the necessary issues

**Guest Mode Loading Bug**
- A bug was observed when using the application as a guest
- In guest mode, some data loads late
- A bug issue will be opened for this problem
- Enes Hamza will be responsible for creating the bug issue

**Issue Closure Deadline**
- The deadline for completing all remaining issues was set as Sunday evening, May 10
- All open issues should be completed by this deadline so that the team can move into full review and presentation preparation

**Full Application Review**
- On Monday, the entire application will be tested from beginning to end
- The goal is to detect remaining bugs, missing features, and inconsistencies before the final presentation

**Pre-Presentation Rehearsals**
- One detailed pre-presentation will be held on Tuesday
- Another detailed pre-presentation will be held on Wednesday
- Both pre-presentations will be recorded
- These recordings will be used to evaluate the presentation flow, timing, and speaker performance

---

## 3. Decisions

- The final presentation will be held on May 14
- The presentation script has been reviewed, and speaker responsibilities have been assigned
- All remaining issues must be completed by Sunday evening, May 10
- Missing E2E automation issues will be opened
- Frontend CI/CD test integration will be checked, and YAML files will be updated if needed
- Missing issues based on current requirements will be identified and created
- Completed frontend tasks without tests will be detected, and test-related issues will be opened
- A bug issue will be created for the guest-mode delayed data loading problem
- The full application will be reviewed from start to finish on Monday
- Detailed pre-presentations will be held and recorded on both Tuesday and Wednesday

---

## 4. Action Items

| Task | Owner |
|------|-------|
| Open automation issues for E2E tests | Mustafa |
| Check whether frontend tests are included in the CI/CD pipeline | Mustafa |
| Update YAML files if frontend tests are not included in CI/CD | Mustafa |
| Review current requirements and identify missing issues | Furkan |
| Open issues for missing requirement-based tasks | Furkan |
| Identify completed frontend tasks whose tests have not been written | Enes Hamza |
| Open test-related issues for completed but untested frontend tasks | Enes Hamza |
| Open a bug issue for delayed data loading in guest mode | Enes Hamza |
| Complete all remaining issues by Sunday evening, May 10 | Everyone |
| Review the full application from beginning to end on Monday | Everyone |
| Conduct and record the Tuesday pre-presentation | Everyone |
| Conduct and record the Wednesday pre-presentation | Everyone |