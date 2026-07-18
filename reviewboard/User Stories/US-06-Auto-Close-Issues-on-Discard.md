# User Story: US-06 - Auto-Close Issues on Discard

## 👤 Stakeholder / PM Perspective
*   **As a**: Code Reviewer
*   **I want to**: Automatically close all associated comment issues as `DROPPED` when a review request transitions to the `DISCARDED` state.
*   **So that**: We do not leave zombie issues marked `OPEN` on abandoned or deleted branches, keeping our code quality metrics clean.

## 📋 Acceptance Criteria
- [ ] Transitioning a review request to `DISCARDED` must iterate through all review comments associated with it.
- [ ] Any comment with `issue_opened = True` and status `OPEN` must be set to `DROPPED`.
- [ ] Database counter fields on the review request must update automatically (e.g. `issue_open_count` decremented to 0, `issue_dropped_count` incremented accordingly).
- [ ] The `comment_issue_status_updated` signals must be sent for each updated comment.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Transaction Hook
*   **File**: `reviewboard/reviews/models/review_request.py`
*   **Changes**: Insert a post-discard interceptor inside the review request close transaction loop:
    1.  Within `close()` under the `DISCARDED` check, query and update all open comments:
        ```python
        # Inside ReviewRequest.close()
        if type == self.DISCARDED:
            self.last_discarded_at = timezone.now()
            
            # Fetch all review comments with open issues
            from reviewboard.reviews.models.base_comment import BaseComment
            from reviewboard.reviews.signals import comment_issue_status_updated
            
            reviews = self.reviews.all()
            for review in reviews:
                # Capture all comment models (diff, file, general)
                for comment_set in (review.comments, review.file_attachment_comments, review.general_comments):
                    open_comments = comment_set.filter(issue_opened=True, issue_status=BaseComment.OPEN)
                    for comment in open_comments:
                        prev_status = comment.issue_status
                        comment.issue_status = BaseComment.DROPPED
                        comment.save(update_fields=['issue_status'])
                        
                        # Note: BaseComment.save() handles CounterField decrements automatically
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_review_request.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_review_request.py
    ```
*   **Test Cases to Add**:
    1.  `test_discard_auto_drops_issues`: Creates a review request, opens an issue on a comment, verifies `issue_open_count` equals 1. Calls `review_request.close(ReviewRequest.DISCARDED)`. Asserts that the comment's `issue_status` transitions to `'D'` (Dropped) and `issue_open_count` updates to 0.
