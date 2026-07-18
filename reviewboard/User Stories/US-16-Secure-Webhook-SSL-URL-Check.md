# User Story: US-16 - Secure Webhook SSL URL Check

## 👤 Stakeholder / PM Perspective
*   **As a**: CISO
*   **I want to**: Block any webhook configuration that uses an unencrypted HTTP URL destination. All outward webhook targets must utilize the secure HTTPS protocol.
*   **So that**: Webhook payload contents (which include reviewer descriptions, comment texts, and user emails) are never transmitted in cleartext over public networks.

## 📋 Acceptance Criteria
- [ ] Attempts to create or update a webhook target configuration via the API using a URL that does not start with `https://` (case-insensitive) must fail validation.
- [ ] An appropriate validation error must be returned detailing that only HTTPS URLs are allowed.
- [ ] Existing HTTP webhook configurations (if any) are blocked from firing, flagging a warning in logs.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Field Validation
*   **File**: `reviewboard/notifications/models.py` or equivalent Webhook model target.
*   **Changes**: Insert a protocol check validator inside the webhook target model's `clean()` method:
    ```python
    from django.core.exceptions import ValidationError

    # Inside WebhookTarget model
    def clean(self):
        super().clean()
        url = self.url
        if url and not url.lower().startswith('https://'):
            raise ValidationError({
                'url': 'Webhooks must utilize secure HTTPS destinations.'
            })
    ```

### Step 2: REST API Integration
*   **File**: `reviewboard/webapi/resources/webhook.py` or similar Webhook resource.
*   **Changes**: In the create/update API resource methods, check and catch `ValidationError` wrapper envelopes:
    ```python
    # Inside WebhookTargetResource.create() / update()
    url = kwargs.get('url')
    if url and not url.lower().startswith('https://'):
        return INVALID_FORM_DATA, {
            'fields': {
                'url': ['Webhooks must utilize secure HTTPS destinations.']
            }
        }
    ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/notifications/tests/test_webhooks.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/notifications/tests/test_webhooks.py
    ```
*   **Test Cases to Add**:
    1.  `test_webhook_http_blocked`: Attempts to register a webhook targeting `http://insecure-listener.com/webhook/` and asserts that the API block resolves to `INVALID_FORM_DATA` (HTTP 400).
    2.  `test_webhook_https_success`: Same as above targeting `https://secure-listener.com/webhook/` and asserts that registration is accepted and returns `201 Created`.
