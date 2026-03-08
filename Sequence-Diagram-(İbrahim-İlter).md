### Definition
A sequence describing how a Guest User browses posts on the map, opens a post to read its full content, attempts to leave a comment, and is redirected to the login screen upon being denied.

---

### Assumptions
- A Guest User can view all posts, stories, and media without authentication.
- Commenting requires a Basic User account; the system blocks the action and prompts login.
- The Login screen receives a `redirect` parameter so the user returns to the same post after authenticating.

## Diagram
<img src="https://github.com/bounswe/bounswe2026group2/blob/main/sequence_diagrams/guestUser_login.png" alt="Quest user login Sequence Diagram" width="800"/>