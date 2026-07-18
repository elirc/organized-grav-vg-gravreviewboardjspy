# Pure JS/TS/React Rewrite User Stories

This document compiles the user stories mapping the core functional modules of our modern pure-React/TypeScript web application. These stories define high-level requirements to guide development sprints.

---

## 🔐 Module 1: Authentication & Account Configuration

### US-REW-01: Modern JWT Sign-in & MFA Authentication
*   **As a**: Platform Developer
*   **I want to**: Authenticate securely using high-security JWT access tokens and configure Multi-Factor Authentication (MFA).
*   **So that**: My account credentials and code access remain protected against interception.
*   **High-Level Requirements**:
    - [ ] Encure credentials checks run against PostgreSQL bcrypt-hashed tables.
    - [ ] Issue signed JWT tokens stored securely inside HttpOnly, SameSite cookies.
    - [ ] Support generating standard TOTP setup QR codes in user preference panels.

### US-REW-02: Type-safe Profile Update Forms
*   **As an**: Authenticated User
*   **I want to**: Update my name, email address, and avatar image using forms carrying instant client-side validation.
*   **So that**: I avoid submission roundtrips on invalid inputs.
*   **High-Level Requirements**:
    - [ ] Validate profile form fields (valid emails, non-empty usernames) using **Zod** schemas in React.
    - [ ] Display real-time error messages next to target inputs.
    - [ ] Restrict profile avatar image sizes to a maximum of 1MB.

---

## 📊 Module 2: Unified Developer Dashboard

### US-REW-03: Reactive Real-Time Review Lists Grid
*   **As a**: Software Engineer
*   **I want to**: See a dynamic list of active review requests (Incoming, Outgoing, and Drafts) that updates immediately as items are published or discarded by peers.
*   **So that**: I always work with the latest triages without manually refreshing my browser.
*   **High-Level Requirements**:
    - [ ] Display requests inside a highly organized shadcn data table.
    - [ ] Establish active WebSocket subscription mappings to push row additions.
    - [ ] Support custom text search filters executing rapid, indexed PostgreSQL lookups.

### US-REW-04: Advanced User Preference Workspace Settings
*   **As a**: User
*   **I want to**: Choose color themes (light, dark, system), dashboard polling intervals, and target SCM highlights.
*   **So that**: My workspace is configured to my viewing comfort.
*   **High-Level Requirements**:
    - [ ] Support system dark-mode toggling using Tailwind styles.
    - [ ] Save configurations inside local user session state stores.

---

## 🔍 Module 3: Modern Diff Viewer Engine

### US-REW-05: Real-time Interactive Code Diff Panel
*   **As a**: Code Reviewer
*   **I want to**: Open details pages and review file changes side-by-side or unified with high-speed syntax highlighting.
*   **So that**: I can easily read edits and understand coding context.
*   **High-Level Requirements**:
    - [ ] Stream diff changes and render rows using grid layouts.
    - [ ] Highlight changes (added lines in green, deleted lines in red).
    - [ ] Integrate bracket-matching and code parsing highlights.

### US-REW-06: Inline Comment Overlay & Rich Text Editor
*   **As a**: Reviewer
*   **I want to**: Click on any line of code inside the diff viewer, write inline comments using a rich markdown editor, and save drafts instantly.
*   **So that**: I can leave precise feedback for code authors.
*   **High-Level Requirements**:
    - [ ] Inject comment boxes directly below selected lines when users click line margins.
    - [ ] Render input textareas using markdown editors (TipTap).
    - [ ] Add draft comments to local state before submission.

---

## 💬 Module 4: Comments, Issues & Resolution Lifecycle

### US-REW-07: Collaborative Real-Time Feedback Feeds
*   **As a**: Review Participant
*   **I want to**: See replies and comment updates posted by other developers in real-time on the review request details page.
*   **So that**: We can collaborate on issue resolutions synchronously.
*   **High-Level Requirements**:
    - [ ] Push updates to open issues directly to connected browser screens.
    - [ ] Play lightweight subtle sound alerts or display notifications on new comments.

### US-REW-08: Interactive Issue Status Management
*   **As a**: Code Author
*   **I want to**: Mark specific reviewer-created issues as "Resolved" or "Dropped" directly from my dashboard.
*   **So that**: My peers know which comments I have addressed.
*   **High-Level Requirements**:
    - [ ] Support clicking status buttons inline next to comments.
    - [ ] Update parent request open issues counts in real-time.

---

## ⚙️ Module 5: Administrative Control & Extensibility

### US-REW-09: Repository Configuration Portal
*   **As an**: Administrator
*   **I want to**: Configure new SCM repository connections (GitHub, GitLab, local SVN) using form validations that verify connection health instantly.
*   **So that**: Developers can upload patches against newly integrated SCM hosts.
*   **High-Level Requirements**:
    - [ ] Form elements verifying connection parameters (SSH keys, SCM credentials).
    - [ ] Call SCM verification endpoints to test connectivity before saving settings.

### US-REW-10: Dynamic Webhooks Dispatcher
*   **As a**: DevOps Engineer
*   **I want to**: Register target webhook URL endpoints that receive immediate JSON payloads on review publications.
*   **So that**: We can trigger CI/CD builds or Slack updates automatically.
*   **High-Level Requirements**:
    - [ ] Expose an administrative webhook register interface.
    - [ ] Dispatch payloads asynchronously with retry pipelines.
