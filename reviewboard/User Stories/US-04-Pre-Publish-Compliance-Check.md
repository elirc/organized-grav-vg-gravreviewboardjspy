# User Story: US-04 - Pre-Publish Compliance Check

## 👤 Stakeholder / PM Perspective
*   **As a**: Compliance Director
*   **I want to**: Automatically block a review request draft from being published if it is flagged as `compliance_review_required` but lacks an associated "compliance review ticket ID" in its custom fields metadata.
*   **So that**: No regulated code releases bypass our audit tracking databases.

## 📋 Acceptance Criteria
- [ ] If a draft has `compliance_review_required = True` but the metadata dictionary `extra_data` does not contain the key `'compliance_ticket_id'`, attempts to publish the draft must be blocked.
- [ ] An informative error message must be returned to the client indicating the publish was blocked due to missing compliance tracking.
- [ ] Successful validation must allow the publish transaction to complete.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Core Model Validation Hook
*   **File**: `reviewboard/reviews/models/review_request_draft.py`
*   **Changes**: Insert a validation check inside the draft's model-level `.publish()` call before copying fields:
    ```python
    # Inside ReviewRequestDraft.publish()
    def publish(self, review_request=None, user=None, trivial=False):
        # 1. Enforce compliance gate
        if self.compliance_review_required:
            ticket_id = (self.extra_data or {}).get('compliance_ticket_id')
            if not ticket_id:
                raise ValidationError(
                    'Publish blocked: Regulated drafts require a valid '
                    '"compliance_ticket_id" in extra_data metadata.'
                )
        
        # 2. Proceed with normal publish copying if validation passes
        super().publish(review_request, user, trivial)
    ```

### Step 2: REST API Error Catching & Routing
*   **File**: [reviewboard/webapi/resources/review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py)
*   **Changes**: Under `ReviewRequestDraftResource.update()`, capture `ValidationError`s thrown during the publish step and wrap them in a standard API error response:
    ```python
    # Inside update() after calling draft.publish()
    try:
        draft.publish(review_request=review_request, user=request.user)
    except ValidationError as e:
        return INVALID_FORM_DATA, {
            'fields': {
                'public': [str(e)]
            }
        }
    ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_review_request_draft.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_review_request_draft.py
    ```
*   **Test Cases to Add**:
    1.  `test_publish_compliance_blocked`: Creates a draft with `compliance_review_required=True` and no `compliance_ticket_id` metadata. Attempts to publish (PUT with `public=True`) and asserts that the API returns `INVALID_FORM_DATA` (HTTP 400).
    2.  `test_publish_compliance_allowed`: Same as above, but supplies `{"extra_data": {"compliance_ticket_id": "COMP-123"}}`. Asserts that the publish completes and returns `200 OK`.
