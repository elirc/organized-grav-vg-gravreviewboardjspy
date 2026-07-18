# User Story: US-08 - Repository API LocalSite Scoping

## 👤 Stakeholder / PM Perspective
*   **As a**: Multi-Tenant Account Owner
*   **I want to**: Enforce that the Repository API endpoints strictly scope and isolate repository visibility by the active `LocalSite` context passed in the request path (e.g. `/s/{localsite}/api/repositories/`).
*   **So that**: Users belonging to organization A cannot discover, count, or query repository configurations owned by organization B.

## 📋 Acceptance Criteria
- [ ] Any HTTP `GET` request targeting repositories on a specific local site must only return repositories bound to that active `LocalSite`.
- [ ] Requests to fetch repository details directly by ID must return `DOES_NOT_EXIST` (HTTP 404) if the repository exists globally but does not belong to the requested local site context.
- [ ] If no local site context is requested, standard public/global repositories must be returned.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: REST API Controller Scoping
*   **File**: [reviewboard/webapi/resources/repository.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/repository.py)
*   **Changes**: Insert dynamic queryset filtering based on the active local site context:
    1.  Locate or override `get_queryset` on `RepositoryResource`:
        ```python
        # Inside RepositoryResource
        def get_queryset(self, request, local_site_name=None, *args, **kwargs):
            # 1. Fetch the local site context if present
            local_site = self.get_local_site(request, local_site_name)
            
            # 2. Scope repositories query
            if local_site:
                return self.model.objects.filter(local_site=local_site)
            else:
                # Returns only global repositories with no local site
                return self.model.objects.filter(local_site__isnull=True)
        ```
    2.  Ensure detailed lookup in `get_object` performs the same assertion checks:
        ```python
        # Inside RepositoryResource
        def get_object(self, request, repository_id, local_site_name=None, *args, **kwargs):
            local_site = self.get_local_site(request, local_site_name)
            try:
                if local_site:
                    return self.model.objects.get(pk=repository_id, local_site=local_site)
                else:
                    return self.model.objects.get(pk=repository_id, local_site__isnull=True)
            except self.model.DoesNotExist:
                raise ObjectDoesNotExist
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_repository.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_repository.py
    ```
*   **Test Cases to Add**:
    1.  `test_get_repositories_scoped_by_localsite`: Creates `LocalSiteA` and repository `RepoA` linked to it. Creates `LocalSiteB` and `RepoB`. Emits a query against `/s/site-a/api/repositories/` and asserts that only `RepoA` is returned.
    2.  `test_get_repository_by_id_cross_site_blocked`: Requests `RepoB`'s ID using `/s/site-a/api/repositories/{id}/` and asserts that response code is 404 (DOES_NOT_EXIST).
