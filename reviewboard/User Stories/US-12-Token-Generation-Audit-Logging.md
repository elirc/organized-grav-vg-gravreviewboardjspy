# User Story: US-12 - Token Generation Audit Logging

## 👤 Stakeholder / PM Perspective
*   **As a**: Compliance Auditor
*   **I want to**: Register a structured log entry inside the system's security logs whenever a user generates, modifies, or deletes an API Token (`WebAPIToken`).
*   **So that**: We maintain complete alignment with SOX and ISO-27001 audit requirements, keeping clear records of all API credential creations.

## 📋 Acceptance Criteria
- [ ] Any token lifecycle modification (create, update, delete) must invoke a centralized audit log recorder.
- [ ] The audit log entry must record the executing user's ID, the token's ID (or masked value, never raw token string), the action taken, client IP, and timezone timestamp.
- [ ] Logs must be directed to standard output or specialized security audit file handlers.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Centralized Security Audit Logger
*   **File**: `reviewboard/webapi/audit.py`
*   **Changes**: Declare a structured logging hook using Python's standard logging library:
    ```python
    import logging

    audit_logger = logging.getLogger('reviewboard.audit.security')

    def log_token_audit(user, token, action, request=None):
        # 1. Mask the token token value to prevent plain-text credential leaks
        masked_token = f"{token.token[:4]}...{token.token[-4:]}" if token.token else "N/A"
        
        # 2. Capture IP
        ip = "Unknown"
        if request:
            x_forwarded_for = request.META.get('HTTP_X_FORWARDED_FOR')
            ip = x_forwarded_for.split(',')[0].strip() if x_forwarded_for else request.META.get('REMOTE_ADDR', 'Unknown')
            
        # 3. Compile audit record
        audit_msg = (
            f"[API-TOKEN-AUDIT] Action: {action} | User: {user.username} (ID: {user.pk}) | "
            f"TokenID: {token.pk} | MaskedToken: {masked_token} | IP: {ip}"
        )
        audit_logger.info(audit_msg)
    ```

### Step 2: Bind to API Token Resource Lifecycle hooks
*   **File**: [reviewboard/webapi/resources/api_token.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/api_token.py)
*   **Changes**: Insert audit log triggers inside `WebAPITokenResource` CRUD handlers:
    1.  Inside `create()` after successful token save:
        ```python
        # Inside create()
        log_token_audit(request.user, new_token, "CREATE", request)
        ```
    2.  Inside `update()` after token save:
        ```python
        # Inside update()
        log_token_audit(request.user, token, "UPDATE", request)
        ```
    3.  Inside `delete()` before deletion:
        ```python
        # Inside delete()
        log_token_audit(request.user, token, "DELETE", request)
        ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_api_token.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_api_token.py
    ```
*   **Test Cases to Add**:
    1.  `test_token_creation_logs_audit`: Mocks the `reviewboard.webapi.audit.audit_logger` using standard `unittest.mock`. Generates a token via POST and asserts that `audit_logger.info` is invoked with a string containing `[API-TOKEN-AUDIT]` and `Action: CREATE`.
