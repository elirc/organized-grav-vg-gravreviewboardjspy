# 25 Mixed Junior/Mid-Level User Stories

This document contains 25 user stories spanning junior and mid-level assignments, featuring high-level implementation plans. Developers can use these plans as templates to break down specific subtasks.

---

## US-MIX-01 (Junior): Dashboard Maintenance Banner

### 👤 User Story
*   **As an**: Administrator
*   **I want to**: Display a warning banner at the top of all user dashboards when system maintenance is scheduled.
*   **So that**: Users are aware of upcoming downtime and can save their drafts beforehand.

### 📋 Acceptance Criteria
- [ ] Render a warning banner above the dashboard grid when `settings.MAINTENANCE_SCHEDULED` is set.
- [ ] Allow administrators to set the maintenance message string from Django settings.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Expose a maintenance configuration variable in `settings.py`. Pass this variable through the dashboard view context mapper.
*   **Front-End**: Update `dashboard.html` template. Insert a conditional layout `<div>` displaying the message banner if active.
*   **Verification**: Write a test verifying the banner appears when the setting is enabled.

---

## US-MIX-02 (Junior): Sort Admin Repositories by Creation Date

### 👤 User Story
*   **As an**: Administrator
*   **I want to**: See newly added SCM repositories sorted at the top of the list in the administration control panel.
*   **So that**: I can easily find and configure recently added repositories without scrolling.

### 📋 Acceptance Criteria
- [ ] Sort repositories in the Admin list view by their creation date in descending order by default.

### 🗺️ High-Level Implementation Plan
*   **Model**: Verify `Repository` model fields carries a creation date timestamp.
*   **Admin Config**: Update the `RepositoryAdmin` model registration configuration. Set default `ordering = ['-date_created']` or similar field mappings.
*   **Verification**: Assert sort order matches in the Admin repository list view.

---

## US-MIX-03 (Mid-Level): Enforce Comments Limit Per Request

### 👤 User Story
*   **As an**: Infrastructure Engineer
*   **I want to**: Limit the total number of comments allowed on a single review request to 500.
*   **So that**: Extremely large discussions do not crash our email servers or slow down page loads due to massive database queries.

### 📋 Acceptance Criteria
- [ ] Block attempts to publish a new comment if the parent review request already carries 500 published comments.
- [ ] Return a clear HTTP `400 Bad Request` or validation error notifying the user of the limit.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: In the comments API resource, count existing comments linked to the target review request before executing saves. Reject requests exceeding 500.
*   **UI Hook**: Add clear validation handling to display warning flags on Backbone comment popups.
*   **Verification**: Write tests posting the 501st comment, asserting that it is blocked.

---

## US-MIX-04 (Junior): Display Total Diff File Upload Size

### 👤 User Story
*   **As a**: Code Author
*   **I want to**: See the total file size of all uploaded diffs combined listed in the review details panel.
*   **So that**: I can monitor the payload weight of my changes before submitting them.

### 📋 Acceptance Criteria
- [ ] Calculate and display the sum of `file_size` metrics for all files in the active `DiffSet`.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Append a simple helper method to `DiffSet` summing the sizes of associated `FileDiff` records.
*   **Front-End**: Update the review request detail template to output this sum in the summary details grid.
*   **Verification**: Verify sum calculations return correct aggregates in unit tests.

---

## US-MIX-05 (Mid-Level): Auto-Assign Reviewers by Code Language

### 👤 User Story
*   **As a**: Team Lead
*   **I want to**: Automatically assign specific review groups based on the primary file extensions detected in uploaded diffs (e.g. assign "Java Group" if diffs contain `.java` changes).
*   **So that**: The appropriate domain experts are notified instantly without requiring manual triages.

### 📋 Acceptance Criteria
- [ ] Parse file extensions in newly uploaded diffs.
- [ ] Auto-populate `target_groups` on the review request if matching patterns are registered.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Register a signal receiver listening to `diffset_uploaded`. Extract file path extensions, consult a language-to-group mapping table, and append groups to `review_request.target_groups`.
*   **Verification**: Upload a diff containing `.js` files in a test and assert that "Frontend Group" is auto-assigned.

---

## US-MIX-06 (Junior): Historical Password Re-use Warning

### 👤 User Story
*   **As an**: Security Auditor
*   **I want to**: Prevent users from changing their password to one of their last 3 used passwords.
*   **So that**: We enforce strong password lifecycle rotation practices.

### 📋 Acceptance Criteria
- [ ] Store hashed history profiles of passwords.
- [ ] Reject password updates that match previous credentials.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Create a history model mapping hashed credentials. Verify and append new hashes during saves, dropping entries older than the last 3.
*   **Forms**: Hook validation rules inside user password change forms.
*   **Verification**: Assert form error notifications block matching password changes.

---

## US-MIX-07 (Mid-Level): Secrets Scanning Validation Gate

### 👤 User Story
*   **As a**: CISO
*   **I want to**: Prevent developers from publishing review requests if their uploaded diffs contain potential plaintext credentials (like AWS keys or private SSH tokens).
*   **So that**: We eliminate credential leak exposures before reviews are published.

### 📋 Acceptance Criteria
- [ ] Scan added lines in newly uploaded diffsets for regex patterns of common API keys.
- [ ] Block the save operation and notify the user if leaks are discovered.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: In the SCM/diff upload processing pipeline, run regex key matchers over lines prefixed with `+`. Throw validation exceptions if matches are found.
*   **API**: Map validation errors to return descriptive warning envelopes.
*   **Verification**: Attempt to upload a patch with mock AWS keys in a test, asserting that it is blocked.

---

## US-MIX-08 (Junior): Custom Description on LocalSite Models

### 👤 User Story
*   **As a**: Multi-Tenant Account Owner
*   **I want to**: Add a description text field to the `LocalSite` configurations model.
*   **So that**: I can log notes detailing the purpose or organization owner of each workspace partition.

### 📋 Acceptance Criteria
- [ ] LocalSite database schema contains a nullable/blank description field with a maximum length of 1,000 characters.
- [ ] Expose this field in the administration panel.

### 🗺️ High-Level Implementation Plan
*   **Model**: Add a `description` field to `LocalSite` and generate migrations.
*   **Admin**: Register description in the `LocalSiteAdmin` fieldsets.
*   **Verification**: Assert description writes successfully from the admin console.

---

## US-MIX-09 (Mid-Level): Review Request Page Views Analytics

### 👤 User Story
*   **As a**: Product Manager
*   **I want to**: Track the total number of page views on each review request.
*   **So that**: We can compile metrics on which requests attract the most engagement.

### 📋 Acceptance Criteria
- [ ] Increment a database counter `view_count` on a review request whenever a user loads its details page.
- [ ] Prevent multiple reloads from the same user session within a 5-minute window from double-counting.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Track view events using session keys to avoid duplication. Use atomic updates (`F()` expressions) to increment counters in the database.
*   **Verification**: Mock view requests in test environments and verify counter increments.

---

## US-MIX-10 (Junior): SCM Host Health Tooltip in Admin Panel

### 👤 Scenario & Onboarding Goal
*   **As an**: Administrator
*   **I want to**: See a quick health status tooltip next to SCM hosts listed in the Admin repositories panel.
*   **So that**: I can immediately spot down hosts without opening SCM logs.

### 📋 Acceptance Criteria
- [ ] Query and render simple health badges in Admin repositories lists.

### 🗺️ High-Level Implementation Plan
*   **UI**: Extend the custom Django admin changelist templates for repositories. Insert visual indicators linked to health checking APIs.
*   **Verification**: Verify status renders in list views.

---

## US-MIX-11 (Mid-Level): Auto-Retry Webhook Dispatches

### 👤 User Story
*   **As an**: Infrastructure Engineer
*   **I want to**: Automatically retry failed outward webhook notifications up to 3 times with exponential backoff if target hosts return errors.
*   **So that**: Temporary network drops do not permanently drop notifications sent to chat rooms or CI pipelines.

### 📋 Acceptance Criteria
- [ ] Queue failed webhook sends and execute retries with escalating backoff intervals (e.g. 5s, 15s, 45s).
- [ ] Drop the notification and log a failure warning if the 3rd retry attempt fails.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Set up a Celery or background task handler for webhook dispatches. Implement retry loops that schedule subsequent tasks on connection exceptions.
*   **Verification**: Mock connection dropouts in tests and assert retry dispatches are scheduled.

---

## US-MIX-12 (Junior): Warning Banner for Empty DiffSets

### 👤 User Story
*   **As a**: Code Reviewer
*   **I want to**: See a warning message if a review request has been published without any associated diff changes uploaded.
*   **So that**: I do not waste time opening requests that do not carry code revisions.

### 📋 Acceptance Criteria
- [ ] Display the banner `"This review request contains no diffs."` on requests lacking `DiffSet` records.

### 🗺️ High-Level Implementation Plan
*   **Front-End**: Update `review_request_box.html`. Add an alert conditional box checking `review_request.diffsets.exists()`.
*   **Verification**: Assert message visibility on empty requests.

---

## US-MIX-13 (Mid-Level): API Access Revocation for Inactive Users

### 👤 User Story
*   **As an**: Security Administrator
*   **I want to**: Instantly block API requests made with active tokens if the owner's Django profile is set to `is_active = False`.
*   **So that**: Terminated employees lose immediate access, even if their API keys are still active in integrations.

### 📋 Acceptance Criteria
- [ ] Reject all token-authenticated REST requests if the token's owner has `is_active = False`.
- [ ] Return `401 Unauthorized` responses.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: In the custom token authentication middleware backend, verify `user.is_active` after checking key validation. Drop the session if inactive.
*   **Verification**: Deactivate a mock profile, make an authenticated request, and assert it is blocked.

---

## US-MIX-14 (Junior): Reviewer Open Issue Counter

### 👤 User Story
*   **As a**: Code Reviewer
*   **I want to**: See a badge displaying the count of open comment issues assigned to me in the header workspace panel.
*   **So that**: I can track blocking suggestions that developers have assigned back to me for verification.

### 📋 Acceptance Criteria
- [ ] Render a badge next to the user profile link showing the number of open comment issues they are assigned to.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Add a context processor mapping the current user's open issue counts.
*   **UI**: Render badge details inside global header templates.
*   **Verification**: Assert counts update as issues are resolved.

---

## US-MIX-15 (Mid-Level): Soft-Delete Review Requests

### 👤 User Story
*   **As an**: Administrator
*   **I want to**: Support soft-deleting review requests instead of hard database wipes.
*   **So that**: Users can recover accidentally deleted requests and compliance teams maintain complete audit logs.

### 📋 Acceptance Criteria
- [ ] Add `is_deleted = True` flag column mappings.
- [ ] Soft-deleted requests must be omitted from dashboards and API listings by default.

### 🗺️ High-Level Implementation Plan
*   **Model**: Add `is_deleted` column to database schemas and filter queryset lookups inside model managers.
*   **Verification**: Assert soft-delete operations keep database records but hide them from lists.

---

## US-MIX-16 (Junior): Email Lowercase Normalization

### 👤 User Story
*   **As a**: Developer
*   **I want to**: Ensure my email address is automatically lowercase when I register.
*   **So that**: I avoid duplicates caused by casing anomalies (like `User@Mail.Com` vs `user@mail.com`).

### 📋 Acceptance Criteria
- [ ] Convert all email values to lowercase before saving to database.

### 🗺️ High-Level Implementation Plan
*   **Form**: Hook conversions inside user creation forms `clean_email()` methods.
*   **Verification**: Assert inputs convert correctly.

---

## US-MIX-17 (Mid-Level): Optimization Indexes on Dashboard Queries

### 👤 User Story
*   **As an**: Infrastructure Engineer
*   **I want to**: Add composite database indexes on review request status, public status, and timestamps.
*   **So that**: Dashboard dashboard query lookups execute cleanly without table scans.

### 📋 Acceptance Criteria
- [ ] Generate composite indexes across high-use query columns.

### 🗺️ High-Level Implementation Plan
*   **Model**: Register index properties inside `class Meta` definitions and create migrations.
*   **Verification**: Run DB analyze tools to verify indexes are utilized during queries.

---

## US-MIX-18 (Junior): Repository Tool Badges on Admin Grid

### 👤 User Story
*   **As an**: Administrator
*   **I want to**: See SCM tool names (e.g. Git, Mercurial) displayed directly in the repository admin list grid.
*   **So that**: I can check repository types without opening each settings detail.

### 📋 Acceptance Criteria
- [ ] Include SCM tool types in the repository list grid columns.

### 🗺️ High-Level Implementation Plan
*   **Admin**: Map `tool` to `list_display` inside the `RepositoryAdmin` model configuration.
*   **Verification**: Assert columns render in the Admin control panel.

---

## US-MIX-19 (Mid-Level): Heavy Search API Query Throttling

### 👤 User Story
*   **As an**: Infrastructure Engineer
*   **I want to**: Throttle the user search API endpoint to 1 call every 5 seconds per authenticated session.
*   **So that**: Automated scrapers cannot harvest our complete user database.

### 📋 Acceptance Criteria
- [ ] Limit search requests to 1 request per 5 seconds per user session.
- [ ] Return `429 Too Many Requests` on exceeding limits.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Apply search decorators checking last query timestamps inside Redis cache keys.
*   **Verification**: Verify multiple search calls inside 5 seconds are blocked.

---

## US-MIX-20 (Junior): Timezone Offset Suffixes on Dashboard Rows

### 👤 User Story
*   **As a**: Distributed Team Member
*   **I want to**: See the timezone abbreviation next to timestamp columns on dashboards.
*   **So that**: I can coordinate reviews across global teams.

### 📋 Acceptance Criteria
- [ ] Append relative timezone symbols (e.g. `PST`, `EST`, `UTC`) to dashboard timestamp values.

### 🗺️ High-Level Implementation Plan
*   **UI**: Format timestamp strings in JS templates using timezone localization tools.
*   **Verification**: Assert abbreviation labels render.

---

## US-MIX-21 (Junior): Log Draft Discard Reversal Actions

### 👤 User Story
*   **As an**: Administrator
*   **I want to**: Log an info-level audit message when a user undoes a review request discard action.
*   **So that**: We track state reversals in our security logs.

### 📋 Acceptance Criteria
- [ ] Write a log entry: `"User {username} reopened discarded review request #{id}"` when discard states are undone.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Add log calls inside `reopen` transaction methods on the review request views.
*   **Verification**: Assert logs capture state change actions.

---

## US-MIX-22 (Mid-Level): Inappropriate Vocabulary Comment Check

### 👤 User Story
*   **As a**: Compliance Director
*   **I want to**: Block users from posting comments that contain inappropriate or forbidden vocabulary.
*   **So that**: We maintain professional compliance standards.

### 📋 Acceptance Criteria
- [ ] Verify comment text bodies against a blocklist pattern dictionary.
- [ ] Reject posts containing inappropriate matches.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Run regex checks inside comment clean operations. Throw validations exceptions on matches.
*   **Verification**: Attempt to post blocked words, asserting it is rejected.

---

## US-MIX-23 (Junior): Unpublished Attachment Warnings

### 👤 User Story
*   **As a**: Developer
*   **I want to**: See a warning banner if my draft contains newly uploaded file attachments that have not been published.
*   **So that**: I don't publish the review request before my mock-ups or screenshots are visible to reviewers.

### 📋 Acceptance Criteria
- [ ] Display an alert warning if a draft carries unpublished file attachments.

### 🗺️ High-Level Implementation Plan
*   **Front-End**: Render alert headers checking attachment statuses in review request templates.
*   **Verification**: Assert alert visibility.

---

## US-MIX-24 (Mid-Level): Time-to-Ship-It Productivity Index

### 👤 User Story
*   **As a**: Engineering Manager
*   **I want to**: Track the duration in hours between the creation of a review request and its first "Ship It!" approval.
*   **So that**: We can calculate review latency indices across projects.

### 📋 Acceptance Criteria
- [ ] Compute and save duration values inside the request database columns upon approval.

### 🗺️ High-Level Implementation Plan
*   **Back-End**: Intercept the first approval update, compute duration differentials, and store values in the database.
*   **Verification**: Assert values calculate correctly.

---

## US-MIX-25 (Junior): Bracket Highlighting in Markdown Editor

### 👤 User Story
*   **As a**: Developer
*   **I want to**: Have bracket matching highlighted when writing markdown descriptions.
*   **So that**: I avoid broken links or bad formatting in my feedback texts.

### 📋 Acceptance Criteria
- [ ] Highlight matching brackets (e.g. `[` and `]`) in edit textareas.

### 🗺️ High-Level Implementation Plan
*   **UI**: Integrate simple matching events in comment editor views.
*   **Verification**: Verify highlights toggle correctly.
