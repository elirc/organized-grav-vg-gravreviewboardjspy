# The Progressive Contribution Ladder

This module outlines a practical contribution ladder to help developers ramp up within **Review Board**, moving from basic validations to core optimization pipelines.

---

## 🪜 The Three-Tier Contribution Ladder

```
[ Entry-Level (Validations) ] ---> [ Mid-Level (API & Features) ] ---> [ Senior-Level (SCM & Diffs) ]
```

---

## 🟢 Tier 1: Good First Contributions (Entry-Level)
*   **Focus Area**: Input validations, static text updates, error formatting, and visual tweaks.
*   **Objective**: Get familiar with backend `pytest` executions, REST payload validations, and front-to-back coordinate paths.
*   **Concrete Code Examples**:
    *   *Task*: Add strict character validations to SCM repository names.
    *   *Execution*:
        1.  Locate `repository.py` inside `reviewboard/webapi/resources/`.
        2.  Identify validation bounds inside the `create` or `update` API endpoints.
        3.  Introduce simple format check filters using regex or string helpers, and return an `INVALID_FORM_DATA` error code if parameters violate constraints.
        4.  Write corresponding `pytest` integration test methods.

---

## 🟡 Tier 2: Mid-Level Contributions (Core Logic & Extensions)
*   **Focus Area**: REST API fields expansion, custom extension hooks, and query optimizations.
*   **Objective**: Work across API and UI boundaries, interface with custom manager scopes, and handle multi-tenant isolation rules.
*   **Concrete Code Examples**:
    *   *Task*: Create a custom pre-publish compliance check hook.
    *   *Execution*:
        1.  Expose a new custom Hook subclass in `reviewboard/extensions/hooks.py` that inherits from `ExtensionHook`.
        2.  Incorporate verification callbacks to query extensions before draft publication.
        3.  Update custom managers in `reviewboard/reviews/managers.py` to prefetch the new relations, ensuring zero N+1 database queries.
        4.  Declare manual TypeScript interface definitions to support Backbone model interactions with the new fields.

---

## 🔴 Tier 3: Senior-Level Contributions (SCM Engines & Core Optimization)
*   **Focus Area**: SCM provider integrations, diff parser algorithms, and background worker queues.
*   **Objective**: Optimize high-traffic database operations, interact with SCM clients, and design scalable transactional pipelines.
*   **Concrete Code Examples**:
    *   *Task*: Optimize Myers diff chunk parsing to prevent CPU bottlenecks on massive patches.
    *   *Execution*:
        1.  Investigate diff compilation behaviors inside `reviewboard/diffviewer/parser.py` and `myersdiff.py`.
        2.  Implement caching strategies or optimize string segmentation operations inside Myers opcode generation arrays to reduce parse times.
        3.  Create new SCM client wrappers inside `reviewboard/scmtools/` (e.g. extending git or perforce engines) to handle custom API hooks from new third-party host environments.
