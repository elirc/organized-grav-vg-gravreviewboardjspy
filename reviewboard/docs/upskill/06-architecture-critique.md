# Architectural Critique & Onboarding Roadmap

This module presents a critical engineering analysis of **Review Board**, outlining the core design scorecards, analyzing major technical trade-offs, and providing a pragmatic 3-month onboarding plan to guide your initial contributions.

---

## 📊 Core Design Scorecard

An assessment of the repository's architecture across four critical engineering dimensions:

| Dimension | Grade | Analysis |
| :--- | :--- | :--- |
| **Modular Structure** | **B+** | Separation of front-end Backbone views from Django API resources is clean. However, the custom WebAPIResource hierarchy is deeply nested, which can make tracing API inheritance paths complex. |
| **Testing Rig** | **A-** | pytest coverage of model methods and API payloads is extensive. The Jasmine front-end tests are comprehensive but could benefit from a unified single-command execution pipeline. |
| **Data Isolation** | **A** | The LocalSite multi-tenancy implementation is robust, securely scoping data across repositories and organizations through explicit manager-level filters. |
| **Performance** | **B** | In-place atomic `CounterField`s are highly optimized for aggregate counts, but Myers diffing calculations for massive diff payloads can become CPU-bound on the web thread. |

---

## ⚖️ Key Architectural Trade-offs

### 1. In-House `WebAPIResource` vs. Django REST Framework (DRF)
*   **Context**: Review Board relies on a custom singleton REST resource library (`djblets.webapi`).
*   **The Trade-off**:
    *   *Pros*: Offers exceptional performance and fine-grained control over payload formats. It was designed before DRF was a mature standard, tailored precisely to Review Board's nested resource structure.
    *   *Cons*: Lacks modern DRF features such as automatic OpenAPI/Swagger schema generation, out-of-the-box serializer validations, and type-safe front-end client generators, necessitating manual TypeScript schema mappings.

### 2. Decoupled Django Signals vs. Dedicated Queue Workers (e.g. Celery)
*   **Context**: Decoupled notification tasks are invoked synchronously inside Django signal listeners.
*   **The Trade-off**:
    *   *Pros*: Simplifies deployment architectures tremendously by not requiring external queue workers (like Celery/RabbitMQ) for baseline installations.
    *   *Cons*: If a receiver execution blocks (e.g. rendering heavy email HTML or resolving a slow SMTP call), it blocks the primary HTTP request thread, which can degrade real-time user experience.

### 3. Atomic `CounterField`s vs. Real-Time SQL `COUNT(*)` Queries
*   **Context**: Counts of active issues on reviews are maintained in real-time counter columns in the database.
*   **The Trade-off**:
    *   *Pros*: Near-instantaneous page render times; reading issue counts is a basic O(1) attribute lookup rather than a heavy, table-scanning O(N) SQL join.
    *   *Cons*: High maintenance complexity. Every lifecycle step—draft deletion, publishing, reopening, or archiving—must carefully coordinate count increments and decrements. Any logic error can cause "counter drift," requiring manual reconciliation scripts.

---

## 🗺️ The Pragmatic 3-Month Onboarding Roadmap

Use this onboarding timeline to establish a strong contribution history in the repository:

### 🗓️ Month 1: Foundational Execution & Quick Wins
*   **Goal**: Master the runtime setup, local test execution, and API validation layers.
*   **Tasks**:
    1.  Follow the [00-fast-track.md](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/docs/upskill/00-fast-track.md) guide to spin up the local development server.
    2.  Locate a minor bug in API request validations or input sanitization.
    3.  Write new `pytest` integration tests inside `reviewboard/webapi/tests/` to assert correct error payloads, verifying boundary assertions.

### 🗓️ Month 2: Middleware & Component Enhancements
*   **Goal**: Modify data flow layers, extend API resources, and work across front-to-back boundaries.
*   **Tasks**:
    1.  Add a new metadata field to the Review Request draft resources (`review_request_draft.py`).
    2.  Expose the field to the frontend by modifying the Backbone model interfaces (`reviewRequestEditorModel.ts`).
    3.  Create an extension hook callback to run compliance assertions on the new field before allowing a draft publish.

### 🗓️ Month 3: Core Optimization & Deep System Extensions
*   **Goal**: Lead performance improvements or build custom SCM integrations.
*   **Tasks**:
    1.  Investigate diff parsing performance, introducing profiling to identify CPU-bound bottlenecks in Myers diffing (`myersdiff.py`).
    2.  Extend a repository hosting service integration (e.g., adding support for custom webhook payloads from git providers).
    3.  Optimize prefetching lookups inside custom managers (`managers.py`) to reduce database query footprints on high-traffic routes.
