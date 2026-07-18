# User Story: US-21 - API Has Open Issues Query Filter

## 👤 Stakeholder / PM Perspective
*   **As a**: QA Team Lead
*   **I want to**: Query the Review Request list API with a custom query parameter: `?has-open-issues=1` (or `=0`).
*   **So that**: Our internal dashboard tools can retrieve and display all review requests that carry unresolved blocking issues, prioritizing them for developer attention.

## 📋 Acceptance Criteria
- [ ] Incorporate the filter parameter `has-open-issues` into the `ReviewRequestResource` list query declarations.
- [ ] If `has-open-issues=1` is provided, filter querysets to return only requests where `issue_open_count > 0`.
- [ ] If `has-open-issues=0` is provided, return requests where `issue_open_count = 0`.
- [ ] If the parameter is missing, return requests regardless of issue counts.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: REST API Controller Filters Mapping
*   **File**: [reviewboard/webapi/resources/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request.py)
*   **Changes**: Update `ReviewRequestResource` class to support the new list query parameter:
    1.  Add `has-open-issues` to the `has_open_issues` list fields parameters on the resource class or within `get_queryset`:
        ```python
        # Inside ReviewRequestResource
        def get_queryset(self, request, *args, **kwargs):
            queryset = super().get_queryset(request, *args, **kwargs)
            
            # 2. Extract and parse parameter
            has_open_issues = request.GET.get('has-open-issues')
            if has_open_issues is not None:
                try:
                    is_true = bool(int(has_open_issues))
                    if is_true:
                        queryset = queryset.filter(issue_open_count__gt=0)
                    else:
                        queryset = queryset.filter(issue_open_count=0)
                except ValueError:
                    pass # Fail silently on invalid format inputs
                    
            return queryset
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_review_request.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_review_request.py
    ```
*   **Test Cases to Add**:
    1.  `test_get_review_requests_filter_has_open_issues`:
        Creates `RequestA` (with `issue_open_count = 2`) and `RequestB` (with `issue_open_count = 0`).
        Emits a list GET request targeting `/api/review-requests/?has-open-issues=1`.
        Asserts that the returned JSON payload only contains `RequestA`.
