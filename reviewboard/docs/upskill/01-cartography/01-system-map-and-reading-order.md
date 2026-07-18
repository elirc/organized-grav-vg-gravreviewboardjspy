# System Landscape and Reading Pathways

This module details the structural layout of Review Board. It is divided into three sections: a system architecture map, a comprehensive glossary of specialized domain terms, and three recommended reading pathways designed to guide your navigation depending on your learning objectives.

---

## 🗺️ High-Level System Architecture Map

```mermaid
graph TD
    classDef client fill:#f9f,stroke:#333,stroke-width:2px;
    classDef server fill:#bbf,stroke:#333,stroke-width:2px;
    classDef db fill:#bfb,stroke:#333,stroke-width:2px;
    classDef ext fill:#fbb,stroke:#333,stroke-width:2px;

    subgraph Client [TypeScript / Backbone.js UI]
        ViewRR[reviewRequestPageView.es6.js]:::client
        ViewEditor[reviewRequestEditorView.ts]:::client
        ModelEditor[reviewRequestEditorModel.ts]:::client
        ModelAttachment[fileAttachmentModel.ts]:::client
    end

    subgraph REST [REST API Layer]
        API_Root[root.py]:::server
        API_RR[review_request.py]:::server
        API_Draft[review_request_draft.py]:::server
        API_Comment[review.py]:::server
    end

    subgraph Core [Django Backend Core]
        ModelRR[review_request.py Model]:::server
        ModelDraft[review_request_draft.py Model]:::server
        ModelComment[review.py Model]:::server
        Signals[signals.py Signals]:::server
    end

    subgraph DiffViewer [Diff & SCM Integration]
        SCMRegistry[scmtools/registry.py]:::server
        GitTool[scmtools/git.py]:::server
        DiffParser[diffviewer/parser.py]:::server
        MyersDiff[diffviewer/myersdiff.py]:::server
    end

    subgraph Storage [Database & Side-Effects]
        DB[(PostgreSQL / MySQL)]:::db
        Email[email/backend.py]:::ext
    end

    %% Client to API
    ViewRR --> ViewEditor
    ViewEditor --> ModelEditor
    ModelEditor -->|HTTP AJAX Requests| API_Draft
    ModelEditor -->|HTTP AJAX Requests| API_RR

    %% API to Core Models
    API_RR --> ModelRR
    API_Draft --> ModelDraft
    API_Comment --> ModelComment

    %% Core Models to DB / Signals
    ModelDraft -->|Publish / Propagate| ModelRR
    ModelRR -->|Emit Signal| Signals
    ModelRR -->|SQL Query| DB
    ModelDraft -->|SQL Query| DB
    Signals -->|Trigger Email Async| Email

    %% SCM & Diff integration
    ModelDraft -->|Associated Diff| DiffParser
    DiffParser --> MyersDiff
    ModelRR --> SCMRegistry
    SCMRegistry --> GitTool
```

---

## 🔍 The Repository Shape

In brief, Review Board is a decoupled full-stack application structured to run efficiently under high multi-platform code review loads. The codebase separates front-end presentation from database models through a highly customized HTTP API layer. The client side relies on structured Backbone.js views and TypeScript models compiled via Vite/Rollup. The backend is a Django 4.2 framework integrating heavily with Beanbag's `djblets` library, which powers the custom REST APIs and permission checks. Crucially, the app includes optimized DB properties (like `CounterField`s) to avoid N+1 query overheads, delegating operations such as diff parsing to Myers differing routines and notifications to decoupled, signal-driven asynchronous tasks.

---

## 📖 Domain Glossary

| Term | Definition | Primary Code Location |
| :--- | :--- | :--- |
| **ReviewRequest** | The central domain entity representing a submission waiting to be reviewed. | [review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py) |
| **ReviewRequestDraft** | A temporary, mutable copy of a ReviewRequest where drafts of summaries, files, and diffs reside until published. | [review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request_draft.py) |
| **WebAPIResource** | Custom class interface wrapping Django models to declare rest endpoints, handle authorization, and format API outputs. | [base.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/base.py) |
| **CounterField** | An optimized database field that aggregates live statistics (like open issue counts) to prevent expensive N+1 SQL joins. | `djblets.db.fields.CounterField` |
| **DiffSet** | A collection of FileDiffs representing the changes made in a review request revision. | [models/diffset.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/models/diffset.py) |
| **FileDiff** | Represents a single file's modifications, storing original/new names, metadata, and detailed diff chunks. | [models/filediff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/models/filediff.py) |
| **SCMTool** | The base abstraction class defining methods for communicating with Git, SVN, Mercurial, or Perforce repositories. | [core.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/scmtools/core.py) |
| **LocalSite** | A multi-tenancy logical boundary used to isolate review requests, users, and repositories within a single instance. | [models/localsite.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/site/models/localsite.py) |
| **ShipIt** | A boolean state on a review indicating that the reviewer has approved the current revision of the code request. | [review.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review.py) |
| **ExtensionHook** | A hook interface allowing developers to dynamically register custom features without modifying the core codebase. | [hooks.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py) |

---

## 🗺️ Recommended Reading Pathways

Use these pathways to explore the codebase based on your specific engineering targets.

### 1. The Core CRUD Pathway
Ideal for understanding standard database entry points, model managers, and REST endpoints.
1.  [reviewboard/reviews/models/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py)
2.  [reviewboard/reviews/models/review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request_draft.py)
3.  [reviewboard/reviews/models/review.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review.py)
4.  [reviewboard/reviews/models/comment.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/comment.py)
5.  [reviewboard/webapi/resources/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request.py)
6.  [reviewboard/webapi/resources/review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py)
7.  [reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts)
8.  [reviewboard/static/rb/js/reviews/views/reviewRequestEditorView.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/views/reviewRequestEditorView.ts)
9.  [reviewboard/reviews/managers.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/managers.py)
10. [reviewboard/reviews/signals.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/signals.py)

### 2. The Custom API & Extensions Pathway
Ideal for learning framework engineering, lifecycle middleware, and custom plugin architectures.
1.  [reviewboard/webapi/base.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/base.py)
2.  [reviewboard/webapi/decorators.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/decorators.py)
3.  [reviewboard/extensions/base.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/base.py)
4.  [reviewboard/extensions/hooks.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py)
5.  [reviewboard/extensions/views.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/views.py)
6.  [reviewboard/settings.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/settings.py)
7.  [reviewboard/urls.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/urls.py)
8.  [reviewboard/admin/views.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/admin/views.py)
9.  [reviewboard/site/models/localsite.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/site/models/localsite.py)
10. [reviewboard/webapi/resources/root.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/root.py)

### 3. The Diffing & SCM Engine Pathway
Ideal for understanding parser implementations, diff block matching, and interfacing with external binaries.
1.  [reviewboard/diffviewer/parser.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/parser.py)
2.  [reviewboard/diffviewer/myersdiff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/myersdiff.py)
3.  [reviewboard/diffviewer/chunk_generator.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/chunk_generator.py)
4.  [reviewboard/diffviewer/differ.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/differ.py)
5.  [reviewboard/scmtools/core.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/scmtools/core.py)
6.  [reviewboard/scmtools/git.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/scmtools/git.py)
7.  [reviewboard/scmtools/perforce.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/scmtools/perforce.py)
8.  [reviewboard/diffviewer/models/diffset.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/models/diffset.py)
9.  [reviewboard/diffviewer/models/filediff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/models/filediff.py)
10. [reviewboard/diffviewer/views.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/views.py)
