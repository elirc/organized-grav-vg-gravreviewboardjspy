# Backend Language Mastery: Key Python Patterns

This module provides JS/TS backend developers with a deep dive into the specific Python design patterns, language constructs, and Django ORM paradigms that drive **Review Board**. We focus on concrete code annotations, decorators, custom managers, and lazy property evaluation.

---

## 🎨 1. Decorators as Aspect-Oriented Middleware

In Python, decorators (`@decorator_name`) are higher-order functions that wrap another function to modify its behavior before or after execution. They are equivalent to **TS Decorators** or **Express/NestJS Middleware guards**.

Let's dissect the custom API decorators in Review Board:

```python
@webapi_check_local_site
@webapi_login_required
@webapi_response_errors(DOES_NOT_EXIST, PERMISSION_DENIED)
def get(self, request, *args, **kwargs):
    # Core logic here
    pass
```

### Deconstruct the Pipeline
1.  **`@webapi_check_local_site`**:
    *   *Purpose*: Intercepts the request and parses out the local site context from the URL parameters.
    *   *JS Analog*: An Express middleware extracting `:tenant_id` from the path: `req.tenant = findTenant(req.params.tenant_id)`.
2.  **`@webapi_login_required`**:
    *   *Purpose*: Assesses the HTTP request session authentication. If the user is anonymous, it blocks execution and immediately responds with a `401 Unauthorized` web API envelope without executing the wrapped function body.
    *   *JS Analog*: A NestJS `@UseGuards(AuthGuard)` annotation.
3.  **`@webapi_response_errors(...)`**:
    *   *Purpose*: A declarative decorator that registers the possible error codes that this endpoint can throw. This is used by automated tools to generate API documentation and client-side SDKs.
    *   *JS Analog*: Swagger/OpenAPI annotations: `@ApiResponse({ status: 403, description: 'Forbidden' })`.

---

## 💡 2. Lazy Evaluation & Getter/Setter Properties

Python uses the `@property` decorator to turn a class method into a read-only or read-write attribute. This is extremely powerful for lazy evaluations, encapsulating complex lookups, or maintaining backwards-compatible API fields.

Let's examine how properties are used on the `ReviewRequest` model:

```python
# Inside ReviewRequest Django model
@property
def approved(self) -> bool:
    """Return whether this review request has been approved."""
    # Calculates approval state dynamically on demand
    approved, failure = self.get_approval_state()
    return approved
```

### Rosetta Comparison: Dynamic Properties

*   **Python**:
    ```python
    class ReviewRequest(models.Model):
        @property
        def approved(self):
            return self._calculate_approved()
    ```
    *Usage*: `is_approved = review_request.approved` (looks like an attribute but runs a function!).

*   **TypeScript**:
    ```typescript
    class ReviewRequest {
        get approved(): boolean {
            return this._calculateApproved();
        }
    }
    ```
    *Usage*: `const isApproved = reviewRequest.approved;`.

---

## ⚙️ 3. Custom Django ORM Model Managers

A Django `Manager` is the interface through which database query operations are provided to Django models. Review Board uses custom managers to enforce multi-tenancy filters (LocalSites), encapsulate optimized prefetching, and run atomic query updates.

Let's examine the custom managers:

```python
# Inside reviewboard/reviews/managers.py
class CommentManager(models.Manager):
    def get_queryset(self):
        # Prefetches review associations automatically to prevent N+1 query limits
        return super().get_queryset().select_related('review', 'review__review_request')
```

### Rosetta Comparison: Database Queries

*   **Python (Django ORM with select_related)**:
    ```python
    # Tells Django to perform a SQL INNER JOIN to pre-populate comments and reviews in a single query
    comments = Comment.objects.select_related('review').filter(issue_opened=True)
    for c in comments:
        print(c.review.user) # No secondary database query triggered!
    ```

*   **TypeScript (Prisma Client with include)**:
    ```typescript
    // Equivalent Prisma prefetch query
    const comments = await prisma.comment.findMany({
        where: { issueOpened: true },
        include: { review: true }
    });
    ```

---

## 🧩 4. Tuple Expansion and List Comprehensions

Python developers heavily rely on list comprehensions and tuple unpacking for concise, performant data transformations.

### List Comprehensions
*   *Definition*: A compact syntax to construct lists.
*   *Code Example*:
    ```python
    # Filter and map in one step
    active_reviewer_usernames = [
        user.username 
        for user in self.target_people.all() 
        if user.is_active
    ]
    ```
*   *JS/TS Equivalent*:
    ```typescript
    const activeReviewerUsernames = self.targetPeople
        .filter(user => user.isActive)
        .map(user => user.username);
    ```

### Tuple Unpacking
*   *Definition*: Unpacking a list or tuple of a fixed size directly into individual variables.
*   *Code Example*:
    ```python
    # Unpacking return values from a function
    approved, approval_failure = self.get_approval_state()
    ```
*   *JS/TS Equivalent*:
    ```typescript
    // Array destructuring
    const [approved, approvalFailure] = self.getApprovalState();
    ```
