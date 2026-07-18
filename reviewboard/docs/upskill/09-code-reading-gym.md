# Code-Reading Gym & Mock Review

This module provides interactive code-reading drills and a mock pull-request code review simulating enterprise-level compliance standards in **Review Board**.

---

## 🏋️ Drill 1: Tracing the `approved` State Property

Let's trace how the dynamic property `approved` computes approval states for a review request:

```python
# From review_request.py
@property
def approved(self) -> bool:
    approved, failure = self.get_approval_state()
    return approved
```

### Trace Table Execution
Assume a user accesses `review_request.approved` on a model instance:

| Step | Method / Operation | File & Line Reference | State Output | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | User calls `rr.approved` | Client call context | Dynamic method invocation | Triggers property callback. |
| **2** | Call `get_approval_state()` | [review_request.py:L1150](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py) | `(approved, failure)` tuple | Resolves approval statuses. |
| **3** | Check active status | [review_request.py:L1155](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py) | Returns `False` if discarded or closed | If closed, fails early. |
| **4** | Query extension hooks | [hooks.py:L200](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py) | Approval hook callback executions | Allows plugins to override approval verdicts. |
| **5** | Fallback validation | [review_request.py:L1170](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py) | Checks "Ship It!" count and open issues | Asserts ship-it count > 0 and open issues == 0. |

---

## 🕵️ Mock Code Review: Junior PR vs Senior Rewrite

Let's review a contribution submitted by a junior developer adding a new API endpoint.

### The Junior's Pull Request (Snippet)
```python
# Junior Code
def get_user_issues_count(request, username):
    # Bug 1: Missing authentication or LocalSite scoping! IDOR vulnerability.
    # Bug 2: N+1 Database search query pattern (loops through comments loading reviews).
    user = User.objects.get(username=username)
    comments = Comment.objects.filter(review__user=user, issue_opened=True)
    
    open_count = 0
    for comment in comments:
        # DB Query executed inside loop to load review details!
        if comment.review.public: 
            open_count += 1
            
    return JsonResponse({"open_issues": open_count})
```

---

### The Senior Staff Critique
> "Thanks for the contribution! We need to make three critical changes before this can pass our review gates:
> 
> 1.  **Security (IDOR)**: The endpoint takes a raw username from the URL path but fails to verify if the requesting user has permissions to see that profile's details or if they belong to the same local site.
> 2.  **Performance (N+1)**: Accessing `comment.review.public` inside the loop triggers a separate database select query for each comment.
> 3.  **ORM Optimizations**: We can leverage Django's aggregate functions and prefetching managers to accomplish this calculation in a single database query, completely avoiding looping."

---

### The Senior's Secure, Optimized Rewrite
Here is how to rewrite the endpoint securely and efficiently:

```python
from django.db.models import Q
from djblets.webapi.decorators import webapi_login_required
from reviewboard.webapi.decorators import webapi_check_local_site

@webapi_check_local_site
@webapi_login_required
def get_user_issues_count(self, request, username, *args, **kwargs):
    # 1. Enforce LocalSite scoping boundaries to isolate user data
    local_site = self.get_local_site(request)
    
    # 2. Prevent IDOR by asserting user belongs to active local site
    if local_site and not local_site.is_accessible_by(request.user):
        return self.get_no_access_error(request)
        
    # 3. Optimized Database Query
    # Uses select_related to pre-fetch reviews in a single JOIN query,
    # completely eliminating the SQL N+1 loop bottleneck.
    open_count = Comment.objects.filter(
        review__user__username=username,
        review__public=True,
        issue_opened=True,
        issue_status=BaseComment.OPEN
    ).select_related('review').count()
    
    return 200, {
        "open_issues_count": open_count
    }
```
