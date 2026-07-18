# User Story: US-14 - Diff Max Files Validation Limits

## 👤 Stakeholder / PM Perspective
*   **As an**: Administrator
*   **I want to**: Block any diff upload that contains more than 1,000 modified files inside the uploaded patch.
*   **So that**: We prevent accidental uploads of vast folders (such as `node_modules/` or compiled assets) that exhaust disk storage, slow down Myers parsing queues, and corrupt diff tables.

## 📋 Acceptance Criteria
- [ ] Uploading a patch file containing more than 1,000 file entries via the API or Web CLI must fail validation.
- [ ] Blocked uploads must return `INVALID_FORM_DATA` containing an appropriate error explaining the 1,000 files limit.
- [ ] Normal/smaller patches must successfully parse and save to the DB.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: REST API Layer Validation
*   **File**: [reviewboard/webapi/resources/diff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/diff.py)
*   **Changes**: Insert boundary length checks inside `DiffResource.create()` before initiating parsing:
    1.  Extract the uploaded patch file stream:
        ```python
        # Inside DiffResource.create()
        def create(self, request, *args, **kwargs):
            if 'path' not in request.FILES:
                return INVALID_FORM_DATA
                
            diff_file = request.FILES['path']
            
            # 2. Count diff headers inside stream without parsing
            # A standard unified diff uses "---" or "+++ " lines to declare file offsets
            file_count = 0
            for line in diff_file:
                # Read line, supporting byte decodes
                try:
                    decoded = line.decode('utf-8', errors='ignore')
                except Exception:
                    continue
                if decoded.startswith('+++ '):
                    file_count += 1
                    if file_count > 1000:
                        return INVALID_FORM_DATA, {
                            'fields': {
                                'path': ['Upload blocked: Patches cannot modify more than 1,000 files.']
                            }
                        }
            
            # 3. Reset stream pointer for downstream parser processing
            diff_file.seek(0)
            
            # Proceed with normal creation
            # ...
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_diff.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_diff.py
    ```
*   **Test Cases to Add**:
    1.  `test_upload_diff_too_large_blocked`: Spawns a mock patch containing 1,001 file blocks (`+++ path/to/file_i`). Asserts that posting this file to the API returns `INVALID_FORM_DATA` (HTTP 400).
    2.  `test_upload_diff_normal_allowed`: Same as above with 10 file blocks. Asserts that the call succeeds and returns `201 Created`.
