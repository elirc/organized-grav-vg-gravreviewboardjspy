# User Story: US-17 - Review Request Description Validation

## 👤 Stakeholder / PM Perspective
*   **As an**: Administrator
*   **I want to**: Limit the Review Request summary field length to a maximum of 255 characters, and prevent summaries composed purely of whitespace or numeric sequences.
*   **So that**: Review dashboards remain legible, readable, and are not corrupted by garbled texts, spam, or automated dump payloads.

## 📋 Acceptance Criteria
- [ ] Summaries posted via drafts must fail if they exceed 255 characters.
- [ ] Summaries composed only of numbers (e.g. `123456`) or whitespace must be rejected with validation error indicators.
- [ ] Clean, alphanumeric summaries under 255 characters must be successfully parsed and stored.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Fields validation
*   **File**: `reviewboard/reviews/models/review_request_draft.py` and `review_request.py`
*   **Changes**: Insert dynamic validation methods inside summary setters:
    ```python
    import re
    from django.core.exceptions import ValidationError

    def validate_review_summary(value):
        if not value or not value.strip():
            raise ValidationError('Summary cannot be empty.')
        if len(value) > 255:
            raise ValidationError('Summary cannot exceed 255 characters.')
        if re.match(r'^\d+$', value.strip()):
            raise ValidationError('Summary cannot consist solely of numeric sequences.')
    ```
*   Reference the validator inside the `summary` fields:
    ```python
    summary = models.CharField(_('summary'), max_length=255, validators=[validate_review_summary])
    ```

### Step 2: REST API Layer Boundary Routing
*   **File**: [reviewboard/webapi/resources/review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py)
*   **Changes**: Integrate validation handling inside `ReviewRequestDraftResource.update()`:
    ```python
    # Inside update()
    summary = kwargs.get('summary')
    if summary is not None:
        try:
            validate_review_summary(summary)
        except ValidationError as e:
            return INVALID_FORM_DATA, {
                'fields': {
                    'summary': [str(e)]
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
    1.  `test_update_summary_numeric_only_blocked`: POSTs `{"summary": "888888"}` and asserts that API returns `INVALID_FORM_DATA`.
    2.  `test_update_summary_too_long_blocked`: POSTs a 256-character summary and asserts that API returns `INVALID_FORM_DATA`.
