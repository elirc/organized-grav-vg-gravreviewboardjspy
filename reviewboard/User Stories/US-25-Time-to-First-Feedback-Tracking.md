# User Story: US-25 - Time-to-First-Feedback Tracking

## 👤 Stakeholder / PM Perspective
*   **As a**: VP of Engineering
*   **I want to**: Record the exact DateTime timestamp when a published review request receives its first public comment or review from another developer.
*   **So that**: We can accurately calculate "Time to First Feedback" metrics across our platform, enabling us to measure code review responsiveness and improve teamwork velocity.

## 📋 Acceptance Criteria
- [ ] Add a nullable `first_feedback_at` (DateTimeField) to the `ReviewRequest` model structure.
- [ ] When a reviewer publishes a review targeting a request (changing the review to public), if the request's `first_feedback_at` is empty, set it to the current timestamp.
- [ ] Serialize `first_feedback_at` in API responses targeting review requests.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Fields Addition (Schema Migration)
*   **File**: `reviewboard/reviews/models/review_request.py`
*   **Changes**: Add `first_feedback_at` field inside the `ReviewRequest` model structure:
    ```python
    first_feedback_at = models.DateTimeField(
        _('first feedback timestamp'),
        null=True,
        blank=True,
        db_index=True
    )
    ```
*   **Generate Schema Migration**:
    ```bash
    python manage.py makemigrations reviews
    ```

### Step 2: Trigger State Update on Review Publish
*   **File**: `reviewboard/reviews/models/review.py`
*   **Changes**: In the `Review.publish()` method handler:
    1.  When a review is published, check if this is the first feedback received by the parent request:
        ```python
        # Inside Review.publish()
        def publish(self, user=None):
            # ... core publish logic ...
            self.public = True
            self.save()
            
            # 2. Check and record first feedback timestamps on parent review request
            review_request = self.review_request
            # Ignore self-reviews (author reviewing own changes)
            if self.user_id != review_request.submitter_id:
                if review_request.first_feedback_at is None:
                    # In-place DB update to ensure atomic writes
                    review_request.__class__.objects.filter(pk=review_request.pk).update(
                        first_feedback_at=timezone.now()
                    )
        ```

### Step 3: API Resource Serialization
*   **File**: [reviewboard/webapi/resources/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request.py)
*   **Changes**: Map field inside `ReviewRequestResource`:
    ```python
    fields = {
        # ... existing fields
        'first_feedback_at': {
            'type': str,
            'description': 'Timestamp when the request received its first public feedback.',
        },
    }
    ```

### Step 4: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_review.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_review.py
    ```
*   **Test Cases to Add**:
    1.  `test_first_feedback_timestamp_recorded`: Creates a review request with `submitter = user_a`. Simulates `user_b` publishing a review. Asserts that the parent request's `first_feedback_at` is populated.
    2.  `test_first_feedback_ignores_author_replies`: Simulates `user_a` publishing a self-review or reply. Asserts that the request's `first_feedback_at` remains empty/None.
