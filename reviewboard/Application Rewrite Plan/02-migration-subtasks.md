# Pure JS/TS/React Rewrite Migration Subtasks

This document lays out the comprehensive roadmap and technical subtasks checklist required to migrate our platform from Django/Python and Backbone.js to modern pure JavaScript/TypeScript and React.

---

## Phase 1: Core Database & Engine Setup

### Task 1.1: Prisma Schema Design & DB Setup
- [ ] Initialize the NestJS codebase directory structure and configure environment variables.
- [ ] Define the Prisma models corresponding to legacy database tables (Users, LocalSites, Repositories, ReviewRequests, Reviews, Comments, ApiTokens).
- [ ] Write DB seeding scripts to populate mock developers, testing repositories, and base permissions models.
- [ ] Execute initial migrations targeting the PostgreSQL container instance.

### Task 1.2: SCM Engine & Diff Parser Implementation
- [ ] Configure standard repository connectors (Node.js clients for GitHub REST API, GitLab API, and subprocess bindings for Subversion/Git local shells).
- [ ] Build a JavaScript/TypeScript Myers Diff Parsing utility. Port the core Python logic from `myersdiff.py` and `patch.py` to TypeScript, generating exact line numbers, edit actions (Add, Delete, Equal), and visual code block changes.
- [ ] Configure file streams uploading raw diff patches directly to AWS S3. Store file references inside PostgreSQL.

---

## Phase 2: REST API Service & Auth Backend

### Task 2.1: Authentication & Access Control
- [ ] Set up **JWT-based authentication** alongside standard cookie sessions in NestJS.
- [ ] Design API Token generation routes. Implement SHA-256 token hashing for storage, with IP address metadata logs.
- [ ] Enforce **LocalSite isolation filters** at the controller level. Ensure all database query scopes consult active client LocalSite ID scopes.

### Task 2.2: Core Review Request Resource Controllers
- [ ] Implement CRUD operations for review requests and drafts.
- [ ] Build transactional save routes that handle drafting logic: copying values from drafts to review request tables upon publishing.
- [ ] Build the comments resource with atomic counters: automatically increment or decrement parent request `issueOpenCount` values using atomic Prisma transaction hooks.

### Task 2.3: Asynchronous Event Services
- [ ] Set up Redis and connect BullMQ for background task processing.
- [ ] Set up asynchronous workers for dispatching notification emails, compiling markdown previews, and triggering outgoing webhook events.

---

## Phase 3: Client React Application (Next.js)

### Task 3.1: Dashboard UI Component & State Management
- [ ] Set up a Next.js App Router workspace, importing Tailwind CSS and configuring standard styling tokens.
- [ ] Create the primary navigation sidebar and dashboard views using **shadcn/ui** layout grids.
- [ ] Implement global client filter states (All, Outgoing, Incoming, Groups, LocalSites) using **Zustand**.
- [ ] Integrate **React Query** for prefetching and managing cache updates on review request arrays.

### Task 3.2: Inline Interactive Diff Viewer
- [ ] Build the core DiffViewer rendering container using React grid layouts (displaying side-by-side or unified diff lines).
- [ ] Bind hover buttons displaying `[+]` icons next to diff line elements.
- [ ] Build custom inline comment dialog modals with rich markdown editing capabilities using **TipTap**.
- [ ] Implement WebSocket room connections: automatically connect users to the active review request channel when opening details views.

### Task 3.3: Administrative Configuration Controls
- [ ] Build the repositories management page, containing setup forms for new SCM sources.
- [ ] Integrate client-side validation libraries (such as **Zod** or **Yup**) to prevent invalid protocol names, short repository strings, or empty SCM passwords.
- [ ] Design active plugin extension toggles displaying descriptive metadata summaries.

---

## Phase 4: Quality Assurance & Cutover Migration

### Task 4.1: Test Rigs Implementation
- [ ] Setup NestJS backend test suites using **Jest** to test controller paths, auth token restrictions, and Myers diff parser edge cases.
- [ ] Set up React component testing suites using **Testing Library** and **Vitest**.
- [ ] Deploy end-to-end integration tests using **Playwright** simulating diff uploads, comment additions, issue resolution workflows, and page reload synchronization events.

### Task 4.2: Data Import & legacy Cutover Pipelines
- [ ] Write a data ingestion script in Node.js connecting to the legacy PostgreSQL database, sanitizing user records, lower-casing email columns, and migrating existing files over to the new schema tables.
- [ ] Conduct automated schema validation tests across imported tables to isolate anomalies.
