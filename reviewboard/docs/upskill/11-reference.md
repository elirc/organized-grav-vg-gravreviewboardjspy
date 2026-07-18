# Codebase Reference & Command Sheet

This module serves as a consolidated quick-reference handbook containing standard development commands, translation syntaxes, a risk registry, and verification protocols for **Review Board**.

---

## 💻 1. Consolidated Command Sheet

Use these standard commands during development, testing, and troubleshooting:

### Development Servers
*   *Start Backend Django Server*:
    ```bash
    python manage.py runserver
    ```
*   *Compile & Watch Frontend Assets (Vite/Rollup)*:
    ```bash
    npm run dev
    ```

### Unit Test Execution
*   *Run All Backend Tests*:
    ```bash
    pytest
    ```
*   *Run Specific Model Test Case*:
    ```bash
    pytest reviewboard/reviews/tests/test_review_request.py::ReviewRequestTests
    ```
*   *Run Client specs*: Run spec compilation and navigate browser to `http://localhost:8080/jasmine/` to trigger frontend test cycles.

---

## 💡 2. Rosetta Syntax Card

A side-by-side cheat sheet mapping primary TypeScript collections and operations to Python equivalents:

```
JavaScript/TypeScript              Python
-----------------------------------------------------------------
arr.push(x)                        arr.append(x)
arr.length                         len(arr)
arr.map(x => x.id)                 [x.id for x in arr]
arr.filter(x => x.active)          [x for x in arr if x.active]
const [a, b] = getTuple()          a, b = get_tuple()
console.log(`Msg: ${var}`)         logger.info(f"Msg: {var}")
this                               self
null / undefined                   None
===                                == (or "is" for identity checks)
```

---

## ⚠️ 3. System Risk Registry

Be aware of these three core architectural risks when building new features:

| Risk Profile | Root Cause | Prevention Protocol |
| :--- | :--- | :--- |
| **Counter Drift** | Mismatches in `CounterField` increment/decrement logic during draft publishes or review deletions. | Always write exhaustive integration tests covering all state transitions (create, delete, publish, reopen). |
| **N+1 SQL Queries** | Accessing related ORM model properties (like `comment.review.user`) inside loops without prefetching. | Always select related objects (`select_related`) or prefetch collections (`prefetch_related`) inside custom managers. |
| **Silent API Drift** | Modifying backend WebAPIResource serialization fields without updating frontend TypeScript interfaces. | Write strict API payload integration tests to validate returned JSON keys against expected schemas. |

---

## 📋 4. Verification Protocol

Use this standard verification template before submitting any pull request:

```markdown
### Verification Log
- [ ] **Tests Executed**: (e.g. `pytest reviewboard/reviews/tests/test_review_request.py`)
- [ ] **SQL Query Footprint Checked**: Verified that zero N+1 database queries are triggered by inspecting console debug query logs.
- [ ] **LocalSite Scoping Scrutinized**: Confirmed that all querysets are securely isolated within the active LocalSite context to protect against IDOR vulnerabilities.
- [ ] **Frontend TS Contracts Maintained**: Confirmed that all Backbone model properties and typescript interface typings precisely align with API payload structures.
```
