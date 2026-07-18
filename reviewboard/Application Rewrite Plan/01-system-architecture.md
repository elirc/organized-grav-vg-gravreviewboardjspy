# Pure JS/TS/React Rewrite System Architecture

This document outlines the conceptual system architecture for rewriting the Review Board application purely with modern JavaScript/TypeScript, React, and adjacent enterprise web frameworks.

---

## 🛠️ Complete Technology Stack Selection

### 1. Front-End / Client Layer
*   **Framework**: **Next.js App Router** (React 19 ecosystem) for hybrid Server-Side Rendering (SSR), static site generation, and optimized client bundles.
*   **Styling**: **Tailwind CSS** + **shadcn/ui** (Radix UI primitives) to build a beautiful, accessible, responsive, premium glassmorphism interface.
*   **State Management**: **Zustand** for global client states (dashboard configs, panel collapse flags) and **React Query (TanStack Query)** for robust server-state caching, prefetching, and automatic mutations syncing.
*   **Rich Text Editor**: **Lexical** or **TipTap** for editing markdown fields with real-time bracket-matching and auto-save capabilities.

### 2. Back-End / API Layer
*   **Runtime & Framework**: **Node.js** running **NestJS** (TypeScript) to construct a clean, highly structured, modular, dependency-injected enterprise REST API.
*   **Database ORM**: **Prisma ORM** for fully type-safe schema modeling, database relations mapping, and lightning-fast database migrations.
*   **Real-time Communication**: **Socket.io** or **native WebSockets** for push synchronization (e.g. comment additions, review publishing events, and issue state updates across active user sessions).

### 3. Asynchronous Task Worker Layer
*   **Background Jobs & Queues**: **BullMQ** (Node.js/Redis backed) to run intensive non-blocking operations asynchronously (e.g. parsing massive Myers diff file uploads, preparing email payloads, triggering outgoing webhook dispatches).

### 4. Database & Infrastructure Services
*   **Primary Database**: **PostgreSQL** for relational schemas, composite indexes, JSONB fields, and transaction isolations.
*   **In-Memory Store / Cache**: **Redis** for rate-limiting, session states, BullMQ job metadata, and short-term API response caching.
*   **Object Storage**: **AWS S3** (or local **MinIO** clusters) to house raw diff patches and uploaded screenshots/attachments.
*   **Containerization**: **Docker** + **Docker Compose** for local dev pipelines, and **Kubernetes** for cloud deployments.

---

## 📐 Service Architecture Layout

Our JS/TS rewrite is partitioned into core decoupled services communicating via a central API Gateway:

```mermaid
graph TD
    Client[React Next.js UI] -->|HTTPS / WSS| GW[API Gateway / NestJS Route Dispatcher]
    
    GW -->|Auth context check| AuthService[Auth & Token Service]
    GW -->|Fetch/Create requests| RequestService[Review Request & Drafting Service]
    GW -->|Upload/Render diffs| DiffService[Diff Parsing & Myers Engine]
    GW -->|Submit reviews/comments| ReviewService[Comment & Issue State Service]
    
    DiffService -->|Store patches| ObjectStore[(S3 / MinIO Object Storage)]
    RequestService -->|ORM query| PG[(PostgreSQL Database)]
    ReviewService -->|Realtime sync| WSS[WebSockets Gateway]
    
    RequestService -->|Dispatch task| Bull[(BullMQ Job Broker)]
    Bull -->|Process jobs| Worker[Background Worker Service]
    
    Worker -->|Send Emails| SES[SMTP/Email Gateway]
    Worker -->|Post events| Webhooks[Webhook Dispatch Engine]
    
    classDef client fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef gateway fill:#ede7f6,stroke:#673ab7,stroke-width:2px;
    classDef service fill:#e8f5e9,stroke:#4caf50,stroke-width:2px;
    classDef store fill:#fff8e1,stroke:#ffc107,stroke-width:2px;
    
    class Client client;
    class GW gateway;
    class AuthService,RequestService,DiffService,ReviewService,Worker service;
    class PG,Redis,ObjectStore,Bull store;
```

---

## 🗄️ Database Schemas (Prisma Models)

Below is the conceptual relational data schema modeled in type-safe Prisma format:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-name"
}

enum RequestStatus {
  DRAFT
  PENDING_REVIEW
  DISCARDED
  SHIPPED
}

enum IssueStatus {
  OPEN
  RESOLVED
  DROPPED
}

model User {
  id            String          @id @default(uuid())
  username      String          @unique
  email         String          @unique
  passwordHash  String
  isActive      Boolean         @default(true)
  dateCreated   DateTime        @default(now())
  
  // Relations
  reviewRequests ReviewRequest[] @relation("SubmittedRequests")
  reviews        Review[]
  tokens         ApiToken[]
  localSites     LocalSite[]     @relation("UserLocalSites")
}

model LocalSite {
  id          String   @id @default(uuid())
  name        String   @unique
  description String?
  dateCreated DateTime @default(now())
  
  // Relations
  users       User[]   @relation("UserLocalSites")
  repositories Repository[]
}

model Repository {
  id          String   @id @default(uuid())
  name        String   @unique
  path        String
  toolName    String   // git, svn, mercurial
  isActive    Boolean  @default(true)
  dateCreated DateTime @default(now())
  
  localSiteId String?
  localSite   LocalSite? @relation(fields: [localSiteId], references: [id])
  
  diffSets    DiffSet[]
}

model ReviewRequest {
  id             String        @id @default(uuid())
  summary        String
  description    String
  status         RequestStatus @default(DRAFT)
  dateCreated    DateTime      @default(now())
  lastUpdated    DateTime      @updatedAt
  firstFeedbackAt DateTime?
  issueOpenCount Int           @default(0)
  
  submitterId    String
  submitter      User          @relation("SubmittedRequests", fields: [submitterId], references: [id])
  
  repositoryId   String
  repository     Repository    @relation(fields: [repositoryId], references: [id])
  
  diffSets       DiffSet[]
  reviews        Review[]
  
  @@index([status, dateCreated])
}

model DiffSet {
  id          String   @id @default(uuid())
  revision    Int      @default(1)
  description String?
  dateCreated DateTime @default(now())
  
  reviewRequestId String
  reviewRequest   ReviewRequest @relation(fields: [reviewRequestId], references: [id])
  
  repositoryId String
  repository   Repository    @relation(fields: [repositoryId], references: [id])
  
  fileDiffs   FileDiff[]
}

model FileDiff {
  id          String   @id @default(uuid())
  sourceFile  String
  destFile    String
  diffDataKey String   // Points to the stored raw diff patch inside Object Storage (S3)
  
  diffSetId   String
  diffSet     DiffSet  @relation(fields: [diffSetId], references: [id])
  
  comments    Comment[]
}

model Review {
  id              String   @id @default(uuid())
  bodyTop         String?
  bodyBottom      String?
  isPublic        Boolean  @default(false)
  dateCreated     DateTime @default(now())
  
  reviewRequestId String
  reviewRequest   ReviewRequest @relation(fields: [reviewRequestId], references: [id])
  
  authorId        String
  author          User     @relation(fields: [authorId], references: [id])
  
  comments        Comment[]
}

model Comment {
  id          String      @id @default(uuid())
  text        String
  firstLine   Int
  numLines    Int
  issueStatus IssueStatus @default(OPEN)
  dateCreated DateTime    @default(now())
  
  reviewId    String
  review      Review      @relation(fields: [reviewId], references: [id])
  
  fileDiffId  String
  fileDiff    FileDiff    @relation(fields: [fileDiffId], references: [id])
}

model ApiToken {
  id          String   @id @default(uuid())
  tokenHash   String   @unique
  description String
  isActive    Boolean  @default(true)
  dateCreated DateTime @default(now())
  
  userId      String
  user        User     @relation(fields: [userId], references: [id])
}
```

---

## 🔄 Core Reactive Data Flows

### 1. Real-time Comment Synchronizing (WebSocket Flow)
1.  **UI Component Action**: Reviewer opens the React DiffViewer panel, selects line 42, writes feedback text, and hits "Save".
2.  **API Event**: React app emits a WebSocket payload targeting the room `review-request:{id}`.
3.  **NestJS Controller Layer**: The Socket.io gateway parses the active auth payload, checks write permissions, commits the draft comment record to PostgreSQL, and broadcasts the event `comment_created` out to all active socket listeners connected to the same room.
4.  **UI Realtime Update**: Connected peer browser views receive the WebSocket payload, triggers a local React Query refetch or cache update, and immediately updates the comment counts badge inline on line 42 without any page reloads.

### 2. Asynchronous Diff File Parsing (Myers Job Flow)
1.  **Diff Upload**: Code author uploads a patch file in Next.js.
2.  **API Dispatch**: Next.js sends the multi-part request to the NestJS repository gateway.
3.  **Storage & Job Queue**: NestJS saves the raw patch file to AWS S3, writes reference metadata in PostgreSQL, and enqueues a new parsing task `parse_diff_opcodes` inside BullMQ (Redis-backed).
4.  **Worker Thread Execution**: An active Node.js worker pulls the parse job, streams the patch from S3, parses SCM metadata, generates the Myers diff diffset opcodes array, and writes results directly to PostgreSQL.
5.  **Reactive Callback**: Once finished, the worker broadcasts the `diff_ready` status. Next.js receives this status event and updates the UI spinner into a green rendering view.
