# User Story: US-07 - Prevent Self-Approval Checks

## 👤 Stakeholder / PM Perspective
*   **As a**: Compliance Manager
*   **I want to**: Ensure that a review request cannot be marked as "approved" based on a "Ship It!" received from the author of the review request themselves.
*   **So that**: We enforce strict peer review compliance guidelines, guaranteeing at least one external developer has signed off on the changes.

## 📋 Acceptance Criteria
- [ ] Self-submitted "Ship It!" entries (posted by the owner of the review request) must be ignored when calculating the request's approval status.
- [ ] If the only "Ship It!" review belongs to the author, `rr.approved` must evaluate to `False` and `approval_failure` must report a specific message.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Core Model Validation Rules
*   **File**: `reviewboard/reviews/models/review_request.py`
*   **Changes**: Update `get_approval_state()` inside `ReviewRequest` to filter out reviews authored by the submitter:
    1.  Locate `get_approval_state` method:
        ```python
        def get_approval_state(self):
            # 1. Base check
            if not self.public:
                return False, 'The review request is not public.'
            
            # 2. Query all reviews that carry a "Ship It!" verdict
            # Exclude reviews where the review's author is equal to the review request submitter
            ship_it_reviews = self.reviews.filter(
                ship_it=True,
                public=True
            ).exclude(user=self.submitter)
            
            # 3. Apply standard criteria
            if not ship_it_reviews.exists():
                return False, 'A review request must have at least one peer "Ship It!" review.'
                
            # Loop through custom hooks if any
            # ...
            return True, None
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_review_request.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_review_request.py
    ```
*   **Test Cases to Add**:
    1.  `test_approval_ignores_self_ship_it`: Creates a review request with `submitter = user_a`. Simulates `user_a` posting a review with `ship_it = True`. Asserts that `review_request.approved` is `False`.
    2.  `test_approval_accepts_peer_ship_it`: Creates same review request, but simulates `user_b` posting the "Ship It!". Asserts that `review_request.approved` resolves to `True`.
