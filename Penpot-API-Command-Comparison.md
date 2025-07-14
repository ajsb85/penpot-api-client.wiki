This table provides a comprehensive comparison of the RPC commands available in the Penpot API, cross-referencing the OpenAPI specification, backend source code, and the current TypeScript client implementation.

**Legend:**
* **✅**: Present / Implemented
* **❌**: Not Found / Not Implemented
* **-**: Not Applicable

---

### User & Authentication Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-profile` | ✅ | ✅ | ✅ | `src/commands/user.ts` | `advanced_example.ts` | Retrieves the full profile of the currently authenticated user. |
| `update-profile` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Updates the current user's full name and language preference. |
| `update-profile-photo` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Uploads and sets a new profile photo for the user. Uses multipart upload. |
| `update-profile-password` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Changes the current user's password. |
| `get-user` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Retrieves the public profile of any user by their ID. |
| `get-access-tokens` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Lists metadata for the current user's Personal Access Tokens. |
| `create-access-token` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Creates a new Personal Access Token for the user. |
| `delete-access-token` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Revokes/deletes a Personal Access Token. |
| `logout` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Invalidates the current user's session token. |
| `login-with-password` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Authenticates a user with email and password to get a session token. |
| `login-with-ldap` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Authenticates a user via an external provider (LDAP, SAML, etc.). |
| `register-profile` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Completes the user registration process. |
| `prepare-register-profile`| ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Prepares the server for a new user registration. |
| `request-profile-recovery`| ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Initiates the password recovery process for a user account. |
| `recover-profile` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Completes the password recovery process using a token. |
| `request-email-change` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Initiates a request to change the user's email address. |
| `update-profile-props` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Updates generic properties on a user's profile. |
| `update-profile-notifications`| ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Updates the user's notification settings. |
| `verify-token` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - | Verifies a generic token (e.g., for email verification). |
| `get-notifications` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - | Fetches user notifications. |

---

### Team Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Retrieves the details of a specific team by its ID. |
| `get-teams` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Retrieves all teams the current user is a member of. |
| `create-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Creates a new team. |
| `update-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Updates the name of an existing team. |
| `delete-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Deletes a team. |
| `get-team-members` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Lists all members of a given team. |
| `delete-team-member` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Removes a user from a team. |
| `update-team-member-role` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Changes the role of an existing team member. |
| `leave-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Allows the current user to leave a team. |
| `create-team-invitations` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Creates and sends invitations to join a team. |
| `get-team-invitations` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Retrieves pending invitations for a team. |
| `delete-team-invitation` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Deletes or revokes a pending team invitation. |
| `create-team-with-invitations`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Creates a new team and sends invitations simultaneously. |
| `update-team-photo` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Updates the profile photo for a team. |
| `update-team-invitation-role`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Updates the role for a pending invitation. |
| `get-team-invitation-token`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Retrieves a team invitation by its token. |
| `create-team-access-request`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Allows a user to request access to a private team. |
| `get-team-stats` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - | Retrieves statistics for a team. |

---

### Project & Folder Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` | Retrieves a specific project (folder). |
| `get-projects` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` | Retrieves all projects for a given team. |
| `create-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` | Creates a new project (folder). |
| `delete-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` | Deletes a project and all its files. |
| `rename-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - | Renames a project. |
| `duplicate-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - | Creates a copy of an entire project. |
| `get-project-files` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - | Lists all files within a specific project. |
| `get-all-projects` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - | Retrieves all projects a user has access to. |
| `move-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - | Moves a project to a different team. |
| `update-project-pin` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - | Pins or unpins a project for a user. |

---

### File Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | `advanced_example.ts` | Retrieves the metadata for a specific file. |
| `create-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | `advanced_example.ts` | Creates a new file in a given team/project. |
| `update-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Updates a file's metadata, such as its name. |
| `delete-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Deletes a file. |
| `duplicate-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Creates a copy of an existing file. |
| `move-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Moves one or more files to a different project/folder. |
| `search-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Searches for files across projects. |
| `get-team-recent-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Gets a list of recently accessed files in a team. |
| `create-share-link` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Creates a public shareable link for a file. |
| `delete-share-link` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Deletes a public shareable link. |
| `rename-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Renames a file. |
| `get-team-shared-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Gets a list of files shared within a team. |
| `set-file-shared` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Sets the sharing properties of a file. |
| `clone-template` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - | Creates a new file from a template. |

---

### File Content & Revisions

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-page` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| `advanced_example.ts` | Retrieves the full data for a specific page within a file. |
| `create-file-snapshot` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| `advanced_example.ts` | Creates a named version (snapshot) of a file. |
| `get-file-snapshots` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - | Lists all named versions (snapshots) of a file. |
| `update-file-snapshot` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - | Updates the name or description of a snapshot. |
| `restore-file-snapshot`| ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - | Restores a file to a previous snapshot. |
| `delete-file-snapshot` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - | Deletes a file snapshot. |
| `import-binfile` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - | Imports a `.penpot` binary file. |
| `export-binfile` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - | Exports a file to `.penpot` binary format. |
| `get-file-fragment` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - | Retrieves a partial data fragment from a file. |
| `get-view-only-bundle` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - | Gets a read-only bundle of file data for rendering. |
| `create-temp-file` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - | Creates a temporary file that can be persisted later. |
| `update-temp-file` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - | Updates a temporary file. |
| `persist-temp-file` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - | Converts a temporary file into a permanent file. |

---

### File Libraries & Assets

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-file-libraries` | ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Retrieves the libraries associated with a file. |
| `link-file-to-library` | ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Links a file to a shared library. |
| `unlink-file-from-library`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Unlinks a file from a library. |
| `upload-file-media-object` | ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Uploads a media asset (e.g., image) to a file. |
| `create-file-media-object-from-url`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Imports a media asset from a URL. |
| `clone-file-media-object` | ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Duplicates a media asset within a file. |
| `create-file-thumbnail` | ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Generates a thumbnail for an entire file. |
| `create-file-object-thumbnail`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Generates a thumbnail for a specific object in a file. |
| `get-file-object-thumbnails`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Retrieves existing thumbnails for multiple objects in a file. |
| `delete-file-object-thumbnail`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - | Deletes an object's thumbnail. |
| `has-file-libraries` | ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Checks if a file has any associated libraries. |
| `get-library-file-references`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Gets references to components from a library. |
| `update-file-library-sync-status`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Updates the sync status of a library within a file. |
| `ignore-file-library-sync-status`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - | Ignores the sync status for a library. |

---

### Comment Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-comments` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Fetches all comments within a given file. |
| `create-comment` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | `advanced_example.ts` | Adds a new comment or creates a new thread. |
| `update-comment` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Edits the text content of an existing comment. |
| `delete-comment` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Deletes a comment. |
| `get-comment-threads` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Retrieves all comment threads in a file. |
| `create-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Creates a new comment thread. |
| `update-comment-thread-status`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Updates a thread's status (e.g., resolved, reopened). |
| `get-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Retrieves a single comment thread. |
| `delete-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Deletes an entire comment thread. |
| `mark-all-threads-as-read`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Marks all comment threads in a file as read for the user. |
| `update-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Updates a property of a comment thread (e.g., its frame). |
| `update-comment-thread-position`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Moves the position of a comment pin. |
| `get-unread-comment-threads`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Retrieves all unread comment threads for the user. |
| `get-profiles-for-file-comments`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - | Gets user profiles for all commenters in a file. |

---

### Font Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-font-variants` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - | Retrieves all variants for a given font family. |
| `create-font-variant` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - | Adds a new font variant (e.g., from an uploaded file). |
| `delete-font` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - | Deletes a font family from a team's library. |
| `update-font` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - | Updates properties of a font family. |
| `delete-font-variant` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - | Deletes a specific font variant. |

---

### Webhook Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-webhooks` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | `advanced_example.ts` | Retrieves all webhooks for a team. |
| `create-webhook` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | `advanced_example.ts` | Creates a new webhook. |
| `update-webhook` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | - | Updates an existing webhook. |
| `delete-webhook` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | `advanced_example.ts` | Deletes a webhook. |

---

### System & Generic Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File | Description & Purpose |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| `get-settings` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - | Retrieves public settings and capabilities of the Penpot instance. |
| `get-auth-providers` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - | Lists configured external authentication providers (SAML, OIDC, etc.). |
| `get-ws-ticket` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | `realtime_example.ts` | Obtains a one-time ticket for authenticating a WebSocket connection. |
| `get-flags` | ❌ | ✅ | ✅ | `src/commands/generic.ts` | - | Retrieves feature flags for the current user. (Found in backend, not OpenAPI). |
| `get-exporter-config` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - | Retrieves configuration details for the file exporting service. |
| `send-user-feedback` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - | Submits user feedback to the configured endpoint. |
| `push-audit-events` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - | Pushes events to the system's audit log. |