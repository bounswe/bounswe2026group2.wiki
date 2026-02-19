### 1. Functional Requirements

#### 1.1 Media Recording & Ingestion

1.1.1 The application shall provide an interface for recording audio and video directly within the application.  
1.1.2 The application shall allow users to upload pre-recorded historical photographs from the device's gallery.

#### 1.2 Geospatial-Temporal Mapping

1.2.1 The application shall map every story to a geospatial coordinate (Latitude/Longitude).  
1.2.2 The application shall execute geospatial queries to display "Stories near me" based on the user's current device location.

#### 1.3 Workflow & Moderation

1.3.1 The system shall enforce a draft state for all new uploads, requiring a user with admin privileges to approve the content before it appears on the public map.

#### 1.4 Platform Compatibility

1.4.1 The application must be developed as a responsive web application accessible via the web browser Chrome.  
1.4.2 The UI must automatically adjust based on the user's device's screen size and orientation.

#### 1.5 Authentication & Authorization

1.5.1 The system shall provide a user authentication mechanism that allows users to register and log in securely.  
1.5.2 The system shall differentiate between authenticated users and unauthenticated users.

#### 1.6 Content Upload Permissions

1.6.1 The system shall allow only authenticated users to upload video, audio, and image content.  
1.6.2 The system shall prevent unauthenticated users from uploading any media or documents.

#### 1.7 Interaction Features (Comments & Likes)

1.7.1 The system shall allow authenticated users to comment on published content.  
1.7.2 The system shall allow authenticated users to like published content.  
1.7.3 The system shall prevent unauthenticated users from posting comments or liking content.  
1.7.4 The system shall allow unauthenticated users to view and consume publicly approved content.

---

### 2. Non-Functional Requirements

#### 2.1 Scope

2.1.1 The application shall allow content upload related to/from all parts of the world.

#### 2.2 Performance

2.2.1 The timeline visualization must render changes in under 2 seconds on a standard 1000Mbits/s internet connection.

#### 2.3 Data limits

2.3.1 The application shall validate file sizes upon upload and reject files exceeding the defined limit.
