# User Story: US-18 - API User LocalSite Profile Exposure

## 👤 Stakeholder / PM Perspective
*   **As a**: Multi-Tenant Administrator
*   **I want to**: Expose a custom boolean field called `is_localsite_admin` on user details returned by the user API resources (specifically `/api/users/` and `/api/users/{username}/`) when queried within a LocalSite context.
*   **So that**: Our client-side frontend views can dynamically identify and render admin-specific action buttons and settings forms for local site managers.

## 📋 Acceptance Criteria
- [ ] Querying user resources within a local site context (e.g. `/s/{localsite}/api/users/{username}/`) must calculate and include `'is_localsite_admin'` inside the serialized response.
- [ ] If no local site context is active, the field must not be exposed or must resolve to `False`.
- [ ] The value must evaluate to `True` if the user is listed in the `LocalSite`'s `admins` relation array.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: REST API Layer Serialization Setup
*   **File**: `reviewboard/webapi/resources/user.py` or similar User resource mapping.
*   **Changes**: Update `UserResource` classes to dynamically calculate the LocalSite administration profiles:
    1.  Add `is_localsite_admin` to the resource's `fields` mapping:
        ```python
        fields = {
            # ... existing fields
            'is_localsite_admin': {
                'type': bool,
                'description': 'Whether the user is an administrator of the active LocalSite.',
            },
        }
        ```
    2.  Implement a dynamic field serializer hook inside `serialize_object` or the corresponding custom method:
        ```python
        # Inside UserResource
        def serialize_is_localsite_admin_field(self, obj, request, *args, **kwargs):
            # 1. Fetch the active local site from the request context
            local_site = self.get_local_site(request, **kwargs)
            if not local_site:
                return False
                
            # 2. Check if the user is listed in the local site's admin array
            # Check with a fast database cached check or membership lookup
            return local_site.admins.filter(pk=obj.pk).exists()
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_user.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_user.py
    ```
*   **Test Cases to Add**:
    1.  `test_is_localsite_admin_serialization_true`: Creates `LocalSiteA`. Registers `UserA` as an administrator of `LocalSiteA`. Queries `UserA` details using `/s/site-a/api/users/user_a/` and asserts that `"is_localsite_admin": true` is returned.
    2.  `test_is_localsite_admin_serialization_false`: Queries the same user via `/api/users/user_a/` (global route) and asserts that `"is_localsite_admin": false` is returned.
