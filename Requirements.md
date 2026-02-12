- FR1: Media Recording & Ingestion
  - The application shall provide an interface for recording audio and video directly within the application.
  - The application shall allow users to upload pre-recorded historical photographs from the device's gallery.
  

- FR2: Geospatial-Temporal Mapping
  - The application shall map every story to a geospatial coordinate (Latitude/Longitude).
  - The application shall execute geospatial queries to display "Stories near me" based on the user's current device location.

- FR3: Workflow & Moderation
  - The system shall enforce a draft state for all new uploads, requiring a user with admin privileges to approve the content before it appears on the public map.

- FR4: Platform Compatibility
  - The application must be developed as a responsive web application accessible via the web browser Chrome.
  - The UI must automatically adjust based on the user's device's screen size and orientation.

- NFR1: Scope
  - The application shall restrict all content to geospatial coordinates within the administrative boundaries of the Republic of Türkiye

- NFR2: Performance
  - The timeline visualization must render changes in under 2 seconds on a standard 1000Mbits/s internet connection.

- NFR3: Data limits
  - The application shall validate file sizes upon upload and reject files exceeding the defined limit.