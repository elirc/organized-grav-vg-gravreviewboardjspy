# User Story: US-13 - Prefetch Target Groups DB Optimizer

## 👤 Stakeholder / PM Perspective
*   **As a**: Performance Engineer
*   **I want to**: Ensure that dashboard query lookups prefetch all associated `target_groups` on every listed `ReviewRequest` in a single SQL operation.
*   **So that**: Rendering review request tables does not trigger slow SQL loops querying group details for each listed entry, lowering page load times from seconds to milliseconds.

## 📋 Acceptance Criteria
- [ ] Querying a list of review requests (such as on dashboard loads or API requests) must pre-populate `target_groups` mappings using `prefetch_related` optimization.
- [ ] Database log profiles must confirm that zero secondary queries are executed when loops iterate over target groups on the returned items.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Manager Database Query Optimization
*   **File**: `reviewboard/reviews/managers.py`
*   **Changes**: Update `ReviewRequestManager` class to consistently add prefetching hooks:
    1.  Locate `get_queryset` method definition on `ReviewRequestManager`:
        ```python
        # Inside ReviewRequestManager
        def get_queryset(self):
            # Incorporate prefetch_related for M2M target_groups
            return super().get_queryset().select_related(
                'submitter', 'repository', 'local_site'
            ).prefetch_related(
                'target_people', 
                'target_groups' # Prefetch reviews groups relations atomically
            )
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_review_request.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_review_request.py
    ```
*   **Test Cases to Add**:
    1.  `test_dashboard_lists_have_zero_nplusone_queries`:
        Uses Django's `assertNumQueries` test helper to strictly count and assert the total query overhead:
        ```python
        def test_dashboard_lists_have_zero_nplusone_queries(self):
            # 1. Seed multiple review requests and groups
            for i in range(10):
                rr = self.create_review_request()
                group = self.create_review_group(name=f'group_{i}')
                rr.target_groups.add(group)
                
            # 2. Assert query count boundary
            # Query count should remain static (e.g. 2 queries: 1 for requests, 1 for M2M prefetch)
            with self.assertNumQueries(2):
                requests = list(ReviewRequest.objects.all())
                for req in requests:
                    # Access M2M cache. If it hits the DB, the assertion crashes
                    groups = list(req.target_groups.all())
        ```
