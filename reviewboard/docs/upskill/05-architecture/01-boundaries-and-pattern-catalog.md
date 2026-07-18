# Architectural Boundaries & Pattern Catalog

This module catalogs the major architectural boundaries and design patterns that govern **Review Board**. Rather than relying on modern heavyweight frameworks like Django REST Framework (DRF) or Celery, Review Board implements specialized, highly optimized in-house patterns to handle code review lifecycles at scale.

---

## 🗺️ Architectural Core Boundaries

Review Board separates operations into distinct domain areas:

```
[ WebAPIResource (HTTP Layer) ] ---> [ Model Manager (DB Optimization) ] ---> [ Models (Business Logic) ] ---> [ Signals (Decoupled Async Work) ]
```

Each boundary is isolated:
*   **WebAPIResource** is the only gatekeeper that accepts HTTP inputs, validates parameters, and parses authentication headers.
*   **Django Models** encapsulate the database structure, entity validations, and state mutations.
*   **Signals** decouple long-running side-effects (e.g. email rendering, indexing, notifications) from standard HTTP request-response cycles.

---

## 📖 Pattern Catalog

Here are the five primary architectural design patterns driving the backend:

### Pattern 1: Declarative API Singleton (WebAPIResource)
*   **Problem**: REST APIs should map cleanly to databases, enforce strict authorization, and be auto-documenting without repeating validation rules.
*   **Solution**: Subclass `WebAPIResource` as a singleton resource mapping directly to a Django model.
*   **Repository Location**: [base.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/base.py)
*   **Key Execution Details**:
    *   Exposes a declarative `fields` dictionary mapping serialization properties.
    *   Maps HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) to class functions (`get`, `create`, `update`, `delete`).
    *   Provides standardized hook overrides for access control:
        ```python
        def has_modify_permissions(self, request, obj, *args, **kwargs):
            return obj.is_mutable_by(request.user)
        ```

### Pattern 2: Decoupled Publisher-Observer (Django Signals)
*   **Problem**: Model mutations (like publishing a review request) require heavy side-effects (e.g. email delivery) that should not block the primary HTTP thread.
*   **Solution**: Implement Django signals as an event-driven pub/sub bus to decouple business flows.
*   **Repository Location**: [signals.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/signals.py)
*   **Key Execution Details**:
    *   Core logic dispatches signals:
        ```python
        review_request_published.send(sender=self.__class__, review_request=self)
        ```
    *   Decoupled listeners capture signals inside notification handlers to render email templates asynchronously, protecting the main thread from email latency.

### Pattern 3: Pluggable Extensibility Microkernel (Extension Hooks)
*   **Problem**: Third-party plugins must be able to extend API resources, add compliance gates, and inject UI elements without modifying the core codebase.
*   **Solution**: Introduce custom `ExtensionHook` classes binding pluggable callbacks to centralized static registries.
*   **Repository Location**: [hooks.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py)
*   **Key Execution Details**:
    *   Extensions register dynamic validations (like `ReviewRequestApprovalHook`) which the core model loops through during state calculations before committing records.

### Pattern 4: Lazy Model Property Wrapper
*   **Problem**: Calculating complex states (such as determining if a review request is approved by running verification checks) requires expensive computations that should only run when requested.
*   **Solution**: Encapsulate lazy calculation logic within read-only property methods.
*   **Repository Location**: [review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py)
*   **Key Execution Details**:
    *   Exposes properties (`commit`, `approved`, `approval_failure`) that dynamically call lazy methods on first access and cache values within the request lifecycle.

### Pattern 5: Atomic Counter Aggregation (CounterField)
*   **Problem**: Tracking and displaying live metadata counts (such as the number of open issues on a review request) through real-time `COUNT(*)` database queries leads to massive performance bottlenecks.
*   **Solution**: Implement `CounterField`s that perform atomic database updates using direct SQL delta calculations.
*   **Repository Location**: [base_comment.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/base_comment.py)
*   **Key Execution Details**:
    *   State changes trigger direct, in-place updates:
        ```python
        CounterField.increment_many(review_request, {old_field: -1, new_field: 1})
        ```
    *   This compiles to a single, optimized SQL query (`UPDATE ... SET count = count + 1`), bypassing ORM load-and-save cycles.
