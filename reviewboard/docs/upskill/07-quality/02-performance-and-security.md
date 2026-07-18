# Performance Optimization & Security Models

This module explores the performance tuning mechanisms and security guardrails implemented in **Review Board**. We detail how to identify and prevent SQL N+1 query races, review caching models, and analyze security protections against Insecure Direct Object Reference (IDOR) and Cross-Site Scripting (XSS).

---

## ⚡ 1. Performance: Mitigating SQL N+1 Query Pitfalls

### The Problem (The N+1 Trap)
In a relational database, accessing related models within a loop (e.g. printing the submitter's username for 50 review requests) will trigger 1 query to fetch the requests, and then **50 secondary queries** to fetch each individual user profile from the database. This pattern instantly degrades database response times.

```
Without Prefetching:
[ SELECT * FROM review_request ] -> Trigger 1 SQL Query
Looping over results:
  [ SELECT * FROM auth_user WHERE id = X ] -> Trigger 50 secondary SQL Queries!
```

### The Solution: Optimized Prefetching
Review Board systematically eliminates N+1 queries using Django's built-in `select_related()` and `prefetch_related()` methods inside custom model managers:

```python
# Inside reviewboard/reviews/managers.py
class ReviewRequestManager(models.Manager):
    def get_queryset(self):
        # 1. select_related performs a SQL INNER JOIN for 1-to-1 or foreign key relations
        # 2. prefetch_related performs a separate optimized multi-ID SELECT for many-to-many relations
        return super().get_queryset().select_related(
            'submitter', 'repository', 'local_site'
        ).prefetch_related(
            'target_people', 'target_groups'
        )
```

#### Best Practices for Custom Code
*   Always use `select_related` for Foreign Key relations (e.g. `submitter`).
*   Always use `prefetch_related` for Many-to-Many associations (e.g. `target_people`).
*   Verify execution footprints by reviewing generated queries inside unit tests or profiling server outputs.

---

## 🔒 2. Security: IDOR Prevention (Access & Scoping)

Insecure Direct Object Reference (IDOR) occurs when an application exposes a reference to an internal database object (like a numeric primary key) without verifying if the requesting user has permission to access it.

### Review Board Scoping Guardrails
To prevent IDOR, Review Board forces rigorous permission evaluations at the API controller boundary:

```python
# Inside ReviewRequestDraftResource.update()
def update(self, request, *args, **kwargs):
    # 1. Scoped Object Retrieval
    # The resource doesn't query objects directly. It delegates to the parent
    # resource managers which strictly filter objects by the active LocalSite.
    review_request = resources.review_request.get_object(request, *args, **kwargs)

    # 2. Enforce Access Guards
    # If the user lacks access rights, immediately abort the execution
    if not self.has_modify_permissions(request, review_request):
        return self.get_no_access_error(request)
```

#### Multi-Site Security scoping
If a user requests an ID that belongs to a `LocalSite` they are not a member of, the API does not respond with "403 Forbidden". Instead, it responds with a **"404 Not Found" (DOES_NOT_EXIST)**. This prevents malicious actors from scanning numeric primary keys to discover private repository listings.

---

## 🎨 3. Security: XSS Prevention (Rich-Text Sanitization)

Cross-Site Scripting (XSS) occurs when an application renders untrusted user input without sanitizing or escaping HTML, allowing malicious scripts to execute in users' browsers.

Review Board manages markdown fields using a specialized validation pipeline:

```
[ User Input (Markdown) ] ---> [ MarkdownFieldsMixin ] ---> [ HTML Sanitizer ] ---> [ Safe DOM Render ]
```

### The Sanitization Pipeline
1.  **Markdown Compilation**: When a user posts markdown comments, Review Board renders markdown to HTML.
2.  **Strict Sanitization**: Before saving or serving compiled HTML, it runs the content through a secure, HTML-sanitizing parser (using standard libraries like Bleach). This strips out malicious script tags (`<script>`), iframe wrappers, or inline JavaScript handlers (`onload`, `onerror`) while preserving benign presentation formatting (`<b>`, `<i>`, code blocks).
3.  **Client-Side Protection**: The front-end Backbone templates systematically escape text elements or bind them to safe rendering frames, preventing direct script execution in browser environments.
