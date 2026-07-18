# User Story: US-02 - Diff Access Authentication Guard

## 👤 Stakeholder / PM Perspective
*   **As a**: Security Administrator
*   **I want to**: Force authentication for all API endpoints serving raw patch files or diff comments (specifically `/api/review-requests/{id}/diffs/` and `/api/review-requests/{id}/diffs/{diff_id}/`).
*   **So that**: Unauthenticated users cannot read proprietary source code or extract IP secrets from our repositories, even if a review request is technically marked public.

## 📋 Acceptance Criteria
- [ ] Any HTTP `GET` request targeting the `DiffResource` endpoints without valid credentials (cookies, API tokens, or OAuth keys) must be blocked.
- [ ] Authenticated users must retain full access to download patches for review requests they have access to.
- [ ] Blocked anonymous requests must return a `401 Unauthorized` web API envelope instead of serving diff structures.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Backend API Controllers
*   **File**: [reviewboard/webapi/resources/diff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/diff.py)
*   **Changes**: Add dynamic authentication assertions directly within the endpoint resolution methods:
    1.  Import standard decorators:
        ```python
        from djblets.webapi.decorators import webapi_login_required
        ```
    2.  Prepend the `@webapi_login_required` decorator to the `get` and `get_list` method handlers on the `DiffResource` class.
    3.  Within the `get` method, enforce additional check assertions on the request user context:
        ```python
        # Inside DiffResource.get()
        @webapi_login_required
        def get(self, request, *args, **kwargs):
            if not request.user.is_authenticated:
                return self.get_no_access_error(request)
            
            # Fetch request and double-check object permissions
            try:
                review_request = resources.review_request.get_object(request, *args, **kwargs)
            except ObjectDoesNotExist:
                return DOES_NOT_EXIST
                
            if not review_request.is_accessible_by(request.user):
                return self.get_no_access_error(request)
                
            return super().get(request, *args, **kwargs)
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_diff.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_diff.py
    ```
*   **Test Cases to Add**:
    1.  `test_get_diff_anonymous_blocked`: Emits a mock `GET` to the diff endpoint without setting credentials, asserting that response stat equals `fail` and returns standard authentication error payload (HTTP 401).
    2.  `test_get_diff_authenticated_success`: Logs in a mock user, requests a valid diff object, and asserts that the raw patch details are successfully returned (HTTP 200).
