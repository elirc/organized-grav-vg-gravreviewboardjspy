# User Story: US-05 - Review Request Timeline Activity Tracking

## 👤 Stakeholder / PM Perspective
*   **As a**: Team Lead
*   **I want to**: Automatically record the exact timestamp when a review request transitions between states: created, published, discarded, or submitted (completed).
*   **So that**: We can generate velocity reports, track code review turnaround times, and identify bottlenecks in our engineering delivery cycles.

## 📋 Acceptance Criteria
- [ ] Add the following timezone-aware DateTime fields to the `ReviewRequest` model: `last_published_at`, `last_discarded_at`, and `last_submitted_at`.
- [ ] Transitioning states (via DB model saves or API mutations) must update the corresponding timestamp column in real-time.
- [ ] The API response wrappers must serialize these timestamp fields to client queries.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Fields Addition (Schema Migration)
*   **File**: `reviewboard/reviews/models/review_request.py`
*   **Changes**:
    1.  Add the new fields to the `ReviewRequest` model definition:
        ```python
        last_published_at = models.DateTimeField(
            _('last published timestamp'),
            null=True,
            blank=True,
            db_index=True
        )
        last_discarded_at = models.DateTimeField(
            _('last discarded timestamp'),
            null=True,
            blank=True,
            db_index=True
        )
        last_submitted_at = models.DateTimeField(
            _('last submitted timestamp'),
            null=True,
            blank=True,
            db_index=True
        )
        ```
    2.  Create database migration file:
        ```bash
        python manage.py makemigrations reviews
        ```

### Step 2: Capture State Transitions inside save / publish / close
*   **File**: `reviewboard/reviews/models/review_request.py`
*   **Changes**: Insert timestamp update overrides directly within transition wrappers:
    1.  Inside `publish()` method, set:
        ```python
        self.last_published_at = timezone.now()
        ```
    2.  Inside `close()` method:
        ```python
        # Check transition state
        if type == self.SUBMITTED:
            self.last_submitted_at = timezone.now()
        elif type == self.DISCARDED:
            self.last_discarded_at = timezone.now()
        ```

### Step 3: API Resource Serialization
*   **File**: [reviewboard/webapi/resources/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request.py)
*   **Changes**: Add fields to serialization mapping:
    ```python
    fields = {
        # ... existing fields
        'last_published_at': {
            'type': str,
            'description': 'Timestamp of last publish action.',
        },
        'last_discarded_at': {
            'type': str,
            'description': 'Timestamp of last discard action.',
        },
        'last_submitted_at': {
            'type': str,
            'description': 'Timestamp of last submit action.',
        },
    }
    ```

### Step 4: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_review_request.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_review_request.py
    ```
*   **Test Cases to Add**:
    1.  `test_publish_records_timestamp`: Asserts that calling `.publish()` sets `last_published_at` to the current system time.
    2.  `test_close_submitted_records_timestamp`: Asserts that closing a review request as `SUBMITTED` sets `last_submitted_at`.
