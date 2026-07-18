# User Story: US-24 - SCM Host Health Validation Endpoint

## 👤 Stakeholder / PM Perspective
*   **As a**: DevOps Engineer
*   **I want to**: Invoke a specialized health status API endpoint on a configured repository (specifically `/api/repositories/{id}/health-check/`).
*   **So that**: Our infrastructure monitoring systems can quickly check SCM repository connectivity (verifying that APIs, passwords, or SSH certificates are valid) and trigger alerts if connections break.

## 📋 Acceptance Criteria
- [ ] Implement a custom API link/sub-resource: `/api/repositories/{id}/health-check/`.
- [ ] Accessing this endpoint must trigger a non-destructive SCM check (e.g. fetching the repository root path or head revision from SCM providers like Git, Subversion, or Perforce).
- [ ] If connection is successful, return `200 OK` with JSON `{"status": "healthy"}`.
- [ ] If connection fails, return `503 Service Unavailable` with `{"status": "unhealthy", "error": "Connection timed out"}`.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: REST API Layer Sub-Resource Integration
*   **File**: [reviewboard/webapi/resources/repository.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/repository.py)
*   **Changes**: Declare a custom API action sub-route on the `RepositoryResource` class:
    1.  Add the route mapping to the sub-resource config declarations:
        ```python
        # Inside RepositoryResource
        # Define a custom action endpoint
        def get_health_check(self, request, repository_id, *args, **kwargs):
            try:
                repository = self.get_object(request, repository_id=repository_id, *args, **kwargs)
            except ObjectDoesNotExist:
                return DOES_NOT_EXIST
                
            # 2. Invoke repository tool health check validation
            try:
                tool = repository.get_scmtool()
                tool.check_repository(repository.path) # Non-destructive SCM ping call
                return 200, {
                    'status': 'healthy',
                    'latency_ms': 42.0 # Mock or timing metric
                }
            except Exception as e:
                return 503, {
                    'status': 'unhealthy',
                    'error': str(e)
                }
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_repository.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_repository.py
    ```
*   **Test Cases to Add**:
    1.  `test_repository_health_check_healthy`: Mocks a successful SCM ping connection, calls the health check route, and asserts status equals `healthy` (HTTP 200).
    2.  `test_repository_health_check_unhealthy`: Injects a connectivity failure into the SCM tool client mock (e.g., throwing a socket timeout), calls the endpoint, and asserts status equals `unhealthy` (HTTP 503).
