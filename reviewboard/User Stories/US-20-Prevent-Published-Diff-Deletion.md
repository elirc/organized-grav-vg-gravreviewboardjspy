# User Story: US-20 - Prevent Published Diff Deletion

## 👤 Stakeholder / PM Perspective
*   **As a**: Compliance Manager
*   **I want to**: Block any API client from deleting a `DiffSet` or `FileDiff` record once the parent review request has been marked as published (`public = True`).
*   **So that**: We guarantee historical review auditability and prevent code audit manipulation where an actor could hide security flaws by erasing diffsets after reviews are finalized.

## 📋 Acceptance Criteria
- [ ] Attempts to send a HTTP `DELETE` request targeting `/api/review-requests/{id}/diffs/{diff_id}/` where the parent review request is public must fail.
- [ ] The API response must return a `403 Forbidden` wrapper with a clear message explaining that published diff records are immutable.
- [ ] Deletion is still allowed on draft/private review requests.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: REST API boundary Validation
*   **File**: [reviewboard/webapi/resources/diff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/diff.py)
*   **Changes**: Insert mutability assertions directly inside the deletion handler methods:
    1.  Override or update the `delete` method on `DiffResource`:
        ```python
        # Inside DiffResource
        def delete(self, request, *args, **kwargs):
            # 1. Fetch related review request
            try:
                review_request = resources.review_request.get_object(request, *args, **kwargs)
            except ObjectDoesNotExist:
                return DOES_NOT_EXIST
                
            # 2. Block deletion if the request has been published
            if review_request.public:
                return PERMISSION_DENIED, {
                    'reason': 'Published diffsets are read-only and cannot be deleted.'
                }
                
            # 3. Proceed with normal draft diffset deletion
            return super().delete(request, *args, **kwargs)
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_diff.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_diff.py
    ```
*   **Test Cases to Add**:
    1.  `test_delete_published_diff_blocked`: Creates a review request with `public=True` containing a diffset. Emits a `DELETE` targeting the diffset resource and asserts that response code is 403 (PERMISSION_DENIED).
    2.  `test_delete_draft_diff_allowed`: Same as above with `public=False` (draft request). Asserts that the deletion completes successfully (HTTP 204).
