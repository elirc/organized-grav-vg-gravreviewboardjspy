# User Story: US-01 - SCM Repository Naming Validation

## 👤 Stakeholder / PM Perspective
*   **As an**: Administrator
*   **I want to**: Enforce that repository names only contain alphanumeric characters, hyphens, and underscores (regex: `^[a-zA-Z0-9_-]+$`) with a maximum length of 64 characters when adding or editing repositories via the API.
*   **So that**: We prevent malformed repository names that could corrupt SCM path mappings, crash shell scripts, or allow command injections.

## 📋 Acceptance Criteria
- [ ] Attempts to create or update a repository via the API with names containing spaces or special characters (like `/`, `\`, `$`, etc.) must fail.
- [ ] Names exceeding 64 characters must return a validation error.
- [ ] Successful validation must save the repository name to the database and return `200 OK` or `201 Created`.
- [ ] Failed validation must return a HTTP `400 Bad Request` wrapper containing the `INVALID_FORM_DATA` error code and a descriptive message.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Base Model Scopes
*   **File**: `reviewboard/scmtools/models.py`
*   **Changes**: Add standard model field validations as a secondary fallback defense line.
    ```python
    import re
    from django.core.exceptions import ValidationError

    def validate_repository_name(value):
        if len(value) > 64:
            raise ValidationError('Repository name cannot exceed 64 characters.')
        if not re.match(r'^[a-zA-Z0-9_-]+$', value):
            raise ValidationError('Repository name can only contain letters, numbers, hyphens, and underscores.')
    ```
*   Reference this validator directly inside the `Repository.name` model field:
    ```python
    name = models.CharField(max_length=64, unique=True, validators=[validate_repository_name])
    ```

### Step 2: REST API boundary Validation
*   **File**: [reviewboard/webapi/resources/repository.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/repository.py)
*   **Changes**: Under the `RepositoryResource` class definition:
    1.  Update the `@webapi_request_fields` decorator parameters for `create` and `update` methods to enforce type and limit constraints.
    2.  Implement boundary regex validations inside the `create` and `update` handlers before saving:
    ```python
    import re
    from djblets.webapi.errors import INVALID_FORM_DATA

    # Inside create() and update()
    name = kwargs.get('name')
    if name:
        if len(name) > 64:
            return INVALID_FORM_DATA, {
                'fields': {
                    'name': ['Repository name cannot exceed 64 characters.']
                }
            }
        if not re.match(r'^[a-zA-Z0-9_-]+$', name):
            return INVALID_FORM_DATA, {
                'fields': {
                    'name': ['Repository name can only contain letters, numbers, hyphens, and underscores.']
                }
            }
    ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_repository.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_repository.py
    ```
*   **Test Cases to Add**:
    1.  `test_create_repository_invalid_chars`: Asserts that posting a name like `"Repo$Name"` returns `INVALID_FORM_DATA`.
    2.  `test_create_repository_too_long`: Asserts that posting a 65-character string returns `INVALID_FORM_DATA`.
    3.  `test_create_repository_success`: Asserts that posting `"valid-repo_123"` successfully saves and returns `201 Created`.
