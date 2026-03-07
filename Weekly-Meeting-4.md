# Weekly Meeting Notes – Week 4

**Date:** 07-03-2026

**Place:** Google Meet

**Participants:**
- [x] Akif Emre Biçen
- [x] Furkan Kaan Biçer
- [x] Beyza Nur Deniz
- [x] İbrahim İlter
- [x] Muhammed Efe Özavcı
- [x] Muhammed Mustafa Öztürkmen
- [x] Enes Hamza Üstün
- [x] Alper Vural

**Note Taker:** Furkan Kaan Biçer

---

## 1. Agenda
- Finalize the class diagrams examined during the lab session.
- Review the sequence diagrams created in the lab and identify possible revisions.

---

## 2. Key Points Discussed
- We discussed whether a **Badge system** was required according to requirement **1.2.3.2** and evaluated how it should be represented in the class diagram.
- We reviewed our previous discussion about the necessity of having an **Admin role** in the system and went over how it should be reflected in the class structure.
- The necessity of introducing a **Report class** was discussed in relation to the Admin's responsibilities in handling reported posts.
- We considered whether a **handler class** should be introduced for map, visual, or media-related elements in the system.
- The need for **constructors in certain classes** was discussed to ensure proper object initialization.

---

## 3. Decisions
- It was decided to **include the Badge class** in the design to satisfy requirement **1.2.3.2**.
- The **Admin role was added as a user type** in the class diagram, and the necessary role-related attributes were included.
- A **Report class was added** to the diagram, and its relationships with other relevant classes were defined.
- It was decided **not to include a handler class** for map, visual, or media elements since the class diagram should focus on the main application classes.
- **Constructors were added** to the classes where they were necessary.

---

## 4. Action Items
| Task | Owner | Issue Link | Deadline |
|-----|------|------|------|
| Create sequence diagram for user changing password | Beyza Nur Deniz | [#44](https://github.com/bounswe/bounswe2026group2/issues/44) | 08.03.2026, 23:59 |
| Sequence Diagram for Basic User liking post | Alper Vural | [#45](https://github.com/bounswe/bounswe2026group2/issues/45) | 08.03.2026, 23:59 |
| Creating Sequence Diagram, Muhammed Efe Özavcı | Muhammed Efe Özavcı | [#46](https://github.com/bounswe/bounswe2026group2/issues/46) | 08.03.2026, 23:59 |
| Creating a Sequence Diagram for a Contributor Creating and Deleting a Post | Furkan Kaan Biçer | [#47](https://github.com/bounswe/bounswe2026group2/issues/47) | 08.03.2026, 23:59 |
| Create sequence diagram for the assigned usecase, Refine the class diagram | Enes Hamza Üstün | [#48](https://github.com/bounswe/bounswe2026group2/issues/48) | 08.03.2026, 23:59 |
| Create a sequence diagram basic user filtering | Muhammed Öztürkmen | [#49](https://github.com/bounswe/bounswe2026group2/issues/49) | 08.03.2026, 23:59| | Create a sequence for guest user | İbrahim İlter | [#50](https://github.com/bounswe/bounswe2026group2/issues/50) | 08.03.2026, 23:59 |
| Sequence diagram for contributor login and seeing stats of a post | Akif Emre Biçen | [#51](https://github.com/bounswe/bounswe2026group2/issues/51) | 08.03.2026, 23:59 |
| Stakeholder meeting with Utkan | Beyza Nur Deniz | [#52](https://github.com/bounswe/bounswe2026group2/issues/52) | 08.03.2026, 23:59 |

---