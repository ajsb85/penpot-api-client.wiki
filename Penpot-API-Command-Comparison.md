This table provides a comprehensive comparison of the RPC commands available in the Penpot API, cross-referencing the OpenAPI specification, backend source code, and the current TypeScript client implementation.

**Legend:**
* **✅**: Present / Implemented
* **❌**: Not Found / Not Implemented
* **-**: Not Applicable

---

### User & Authentication Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-profile` | ✅ | ✅ | ✅ | `src/commands/user.ts` | `advanced_example.ts` |
| `update-profile` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `update-profile-photo` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `update-profile-password` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `get-user` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `get-access-tokens` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `create-access-token` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `delete-access-token` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `logout` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `login-with-password` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `login-with-ldap` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `register-profile` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `prepare-register-profile`| ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `request-profile-recovery`| ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `recover-profile` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `request-email-change` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `update-profile-props` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `update-profile-notifications`| ✅ | ✅ | ✅ | `src/commands/user.ts` | - |
| `verify-token` | ✅ | ✅ | ✅ | `src/commands/auth.ts` | - |
| `get-notifications` | ✅ | ✅ | ✅ | `src/commands/user.ts` | - |

---

### Team Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `get-teams` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `create-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `update-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `delete-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `get-team-members` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `delete-team-member` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `update-team-member-role` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `leave-team` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `create-team-invitations` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `get-team-invitations` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `delete-team-invitation` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `create-team-with-invitations`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `update-team-photo` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `update-team-invitation-role`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `get-team-invitation-token`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `create-team-access-request`| ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |
| `get-team-stats` | ✅ | ✅ | ✅ | `src/commands/teams.ts` | - |

---

### Project & Folder Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` |
| `get-projects` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` |
| `create-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` |
| `delete-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | `advanced_example.ts` |
| `rename-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - |
| `duplicate-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - |
| `get-project-files` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - |
| `get-all-projects` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - |
| `move-project` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - |
| `update-project-pin` | ✅ | ✅ | ✅ | `src/commands/projects.ts` | - |

---

### File Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | `advanced_example.ts` |
| `create-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | `advanced_example.ts` |
| `update-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `delete-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `duplicate-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `move-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `search-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `get-team-recent-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `create-share-link` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `delete-share-link` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `rename-file` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `get-team-shared-files` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `set-file-shared` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |
| `clone-template` | ✅ | ✅ | ✅ | `src/commands/files.ts` | - |

---

### File Content & Revisions

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-page` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| `advanced_example.ts` |
| `create-file-snapshot` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| `advanced_example.ts` |
| `get-file-snapshots` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - |
| `update-file-snapshot` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - |
| `restore-file-snapshot`| ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - |
| `delete-file-snapshot` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - |
| `import-binfile` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - |
| `export-binfile` | ✅ | ✅ | ✅ | `src/commands/file-content.ts`| - |
| `get-file-fragment` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - |
| `get-view-only-bundle` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - |
| `create-temp-file` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - |
| `update-temp-file` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - |
| `persist-temp-file` | ✅ | ✅ | ✅ | `src/commands/file-content.ts` | - |

---

### File Libraries & Assets

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-file-libraries` | ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |
| `link-file-to-library` | ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |
| `unlink-file-from-library`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |
| `upload-file-media-object` | ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `create-file-media-object-from-url`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `clone-file-media-object` | ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `create-file-thumbnail` | ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `create-file-object-thumbnail`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `get-file-object-thumbnails`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `delete-file-object-thumbnail`| ✅ | ✅ | ✅ | `src/commands/assets.ts` | - |
| `has-file-libraries` | ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |
| `get-library-file-references`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |
| `update-file-library-sync-status`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |
| `ignore-file-library-sync-status`| ✅ | ✅ | ✅ | `src/commands/libraries.ts` | - |

---

### Comment Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-comments` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `create-comment` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | `advanced_example.ts` |
| `update-comment` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `delete-comment` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `get-comment-threads` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `create-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `update-comment-thread-status`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `get-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `delete-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `mark-all-threads-as-read`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `update-comment-thread` | ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `update-comment-thread-position`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `get-unread-comment-threads`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |
| `get-profiles-for-file-comments`| ✅ | ✅ | ✅ | `src/commands/comments.ts` | - |

---

### Font Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-font-variants` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - |
| `create-font-variant` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - |
| `delete-font` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - |
| `update-font` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - |
| `delete-font-variant` | ✅ | ✅ | ✅ | `src/commands/fonts.ts` | - |

---

### Webhook Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-webhooks` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | `advanced_example.ts` |
| `create-webhook` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | `advanced_example.ts` |
| `update-webhook` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | - |
| `delete-webhook` | ✅ | ✅ | ✅ | `src/commands/webhooks.ts` | `advanced_example.ts` |

---

### System & Generic Commands

| Command Name | OpenAPI | Backend | Client Implemented | Implementation File | Example File |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `get-settings` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - |
| `get-auth-providers` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - |
| `get-ws-ticket` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | `realtime_example.ts` |
| `get-flags` | ❌ | ✅ | ✅ | `src/commands/generic.ts` | - |
| `get-exporter-config` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - |
| `send-user-feedback` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - |
| `push-audit-events` | ✅ | ✅ | ✅ | `src/commands/generic.ts` | - |