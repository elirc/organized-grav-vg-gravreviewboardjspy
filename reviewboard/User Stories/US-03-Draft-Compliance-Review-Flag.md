# User Story: US-03 - Draft Compliance Review Flag

## 👤 Stakeholder / PM Perspective
*   **As a**: Compliance Manager
*   **I want to**: Add a boolean field called `compliance_review_required` on all review request drafts, along with exposing it on the draft API resource.
*   **So that**: We can identify and filter drafts that touch regulated assets and flag them for automatic audit reviews before they are published to public boards.

## 📋 Acceptance Criteria
- [ ] The `review_request_draft` database table must carry a nullable/default boolean column `compliance_review_required`.
- [ ] API responses targeting draft resources must serialize this property.
- [ ] Users with permission must be able to change this field via HTTP `PUT` payloads targeting the draft URL.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Database Model Changes (Schema Migration)
*   **File**: `reviewboard/reviews/models/review_request_draft.py`
*   **Changes**: Add the model property field declaration inside the `ReviewRequestDraft` class:
    ```python
    compliance_review_required = models.BooleanField(
        _('compliance review required'),
        default=False,
        help_text=_('Whether this draft requires compliance team validation.')
    )
    ```
*   **Generate Schema Migration**:
    ```bash
    python manage.py makemigrations reviews
    ```

### Step 2: REST API Serialization Extension
*   **File**: [reviewboard/webapi/resources/review_request_draft.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py)
*   **Changes**: Update `ReviewRequestDraftResource` declarations to serialize and accept edits on this new property:
    1.  Add `compliance_review_required` to the `fields` dictionary mapping:
        ```python
        fields = {
            # ... existing fields
            'compliance_review_required': {
                'type': bool,
                'description': 'Whether this draft requires compliance validation.',
            },
        }
        ```
    2.  Update `update()` method to parse, validate, and write the attribute from `kwargs`:
        ```python
        # Inside update() method
        if 'compliance_review_required' in kwargs:
            draft.compliance_review_required = kwargs['compliance_review_required']
            # Add to list of fields to save
            save_fields.append('compliance_review_required')
        ```

### Step 3: Front-End Model Binding
*   **File**: [reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts)
*   **Changes**: Expose the attribute on the client-side Backbone model:
    1.  Add property typing declaration inside `ReviewRequestDraftAttributes`:
        ```typescript
        export interface ReviewRequestDraftAttributes {
            // ... existing attributes
            complianceReviewRequired: boolean;
        }
        ```
    2.  Configure Backbone parse/toJSON serialization mapping inside the model:
        ```typescript
        // Mapping in toJSON/parse hooks
        parse(response) {
            const data = super.parse(response);
            data.complianceReviewRequired = response.draft.compliance_review_required;
            return data;
        }
        ```

### Step 4: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_review_request_draft.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_review_request_draft.py
    ```
*   **Test Cases to Add**:
    1.  `test_update_compliance_flag`: Emits a `PUT` with `{"compliance_review_required": true}` and asserts that the field returns `True` in the serialized output and DB model.
