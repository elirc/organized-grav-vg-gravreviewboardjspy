# User Story: US-10 - WebAPI Token IP Tracking

## 👤 Stakeholder / PM Perspective
*   **As an**: IT Security Auditor
*   **I want to**: Record the exact IP address and DateTime timestamp whenever a custom `WebAPIToken` is used to authenticate an API request.
*   **So that**: We can perform comprehensive audit trails, detect anomalies (like credentials used from unexpected geo-locations), and revoke compromised tokens.

## 📋 Acceptance Criteria
- [ ] Add `last_used_ip` (GenericIPAddressField) and `last_used_at` (DateTimeField) to the `WebAPIToken` model definition.
- [ ] When an API request is authenticated successfully via a token, update these fields using a non-blocking database call or non-blocking write method.
- [ ] Expose these values on the token detail responses in the API for administrators.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Fields Addition (Schema Migration)
*   **File**: `reviewboard/webapi/models.py` or equivalent WebAPIToken model file.
*   **Changes**: Add fields inside the token model structure:
    ```python
    last_used_ip = models.GenericIPAddressField(
        _('last used IP address'),
        null=True,
        blank=True
    )
    last_used_at = models.DateTimeField(
        _('last used timestamp'),
        null=True,
        blank=True
    )
    ```
*   **Generate Schema Migration**:
    ```bash
    python manage.py makemigrations webapi
    ```

### Step 2: Intercept Authentication Pipeline
*   **File**: `reviewboard/webapi/auth_backends.py` or where token validation occurs.
*   **Changes**: In the authentication backend where `WebAPIToken` is resolved:
    1.  After a token is successfully validated, capture the client's IP from the request object and update the model columns:
        ```python
        # Inside Token authentication handler
        def authenticate(self, request, token_value=None):
            # ... resolve token ...
            if token:
                # Extract IP safely, supporting reverse proxy headers
                x_forwarded_for = request.META.get('HTTP_X_FORWARDED_FOR')
                if x_forwarded_for:
                    ip = x_forwarded_for.split(',')[0].strip()
                else:
                    ip = request.META.get('REMOTE_ADDR')
                
                # Perform an in-place DB update bypass to prevent hitting save signals
                token.__class__.objects.filter(pk=token.pk).update(
                    last_used_ip=ip,
                    last_used_at=timezone.now()
                )
                return token.user
        ```

### Step 3: API Response Serialization
*   **File**: [reviewboard/webapi/resources/api_token.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/api_token.py)
*   **Changes**: Update `WebAPITokenResource` class mappings:
    ```python
    fields = {
        # ... existing fields
        'last_used_ip': {
            'type': str,
            'description': 'IP address last used to authenticate.',
        },
        'last_used_at': {
            'type': str,
            'description': 'Timestamp of last authentication.',
        },
    }
    ```

### Step 4: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_api_token.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_api_token.py
    ```
*   **Test Cases to Add**:
    1.  `test_token_usage_records_ip`: Generates an API token. Makes an authenticated API call mimicking client IP `'198.51.100.42'`. Asserts that the database values for `last_used_ip` and `last_used_at` are correctly populated post-request.
