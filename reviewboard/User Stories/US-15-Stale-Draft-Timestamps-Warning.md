# User Story: US-15 - Stale Draft Timestamps Warning

## 👤 Stakeholder / PM Perspective
*   **As a**: Code Author
*   **I want to**: See a visual warning or an API indicator flag (`is_stale_draft: true`) if my active review request draft carries a modification timestamp that is older than the repository's HEAD revision or the latest uploaded diffset's timestamp.
*   **So that**: I avoid publishing drafts that contain outdated code suggestions or conflict with parallel commits.

## 📋 Acceptance Criteria
- [ ] Expose `is_stale_draft` as a dynamically computed boolean property on the `ReviewRequestDraft` and `ReviewRequest` models.
- [ ] If a draft's `last_updated` is older than the latest `DiffSet`'s `timestamp` for that review request, `is_stale_draft` must evaluate to `True`.
- [ ] Serialize `is_stale_draft` into the JSON api responses targeting drafts and review requests.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Lazy Property calculation
*   **File**: `reviewboard/reviews/models/review_request_draft.py`
*   **Changes**: Implement the lazy property logic under the `ReviewRequestDraft` class:
    ```python
    @property
    def is_stale_draft(self) -> bool:
        """Return whether this draft is stale compared to newer diffs."""
        # 1. Fetch the parent review request's diffsets
        review_request = self.review_request
        latest_diff = review_request.diffsets.order_by('-timestamp').first()
        
        # 2. Check if a newer diff exists post-dating the draft's save time
        if latest_diff and latest_diff.timestamp > self.last_updated:
            return True
        return False
    ```

### Step 2: REST API Serialization Extension
*   **File**: [reviewboard/webapi/resources/review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py)
*   **Changes**: Map the dynamic property to serialized properties:
    ```python
    # Inside fields mapping:
    fields = {
        # ... existing fields
        'is_stale_draft': {
            'type': bool,
            'description': 'Whether this draft is older than the latest uploaded diff.',
        },
    }
    ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_review_request_draft.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_review_request_draft.py
    ```
*   **Test Cases to Add**:
    1.  `test_is_stale_draft_calculation`: Creates a draft. Creates a newer `DiffSet` using raw Django DB saves to post-date the draft timestamp. Asserts that requesting the draft details returns `"is_stale_draft": true` in the API payload.
