# User Story: US-22 - Anonymous API Rate Throttling

## 👤 Stakeholder / PM Perspective
*   **As an**: Infrastructure Engineer
*   **I want to**: Limit unauthenticated (anonymous) API clients to a maximum of 60 requests per minute on all resource-heavy routes (such as fetching diffs or searching users).
*   **So that**: We protect our servers from Denial of Service (DoS) attacks, brute-force scans, or scraping scripts that exhaust database connection pools.

## 📋 Acceptance Criteria
- [ ] Requests originating from unauthenticated sessions that exceed 60 requests within a rolling 60-second window must be rejected.
- [ ] Throttled calls must immediately return an HTTP `429 Too Many Requests` envelope.
- [ ] Include standard headers: `Retry-After` (declaring seconds remaining to wait).

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Throttling Middleware or API Decorators
*   **File**: `reviewboard/webapi/decorators.py` or equivalent api helper file.
*   **Changes**: Declare a rolling limit check using Redis or Django cache pools:
    ```python
    import time
    from django.core.cache import cache
    from djblets.webapi.errors import WebAPIError

    # Custom rate-limiting error class
    RATE_LIMIT_EXCEEDED = WebAPIError(
        429,
        'API rate limit exceeded. Please try again later.',
        http_status=429
    )

    def throttle_anonymous_requests(limit=60, period=60):
        def decorator(view_func):
            def _wrapped(self, request, *args, **kwargs):
                if not request.user.is_authenticated:
                    # 1. Identify client by IP
                    ip = request.META.get('REMOTE_ADDR')
                    cache_key = f"rate_limit_anon_{ip}"
                    
                    # 2. Query request history
                    now = time.time()
                    requests_history = cache.get(cache_key, [])
                    
                    # 3. Clean records outside period
                    requests_history = [t for t in requests_history if now - t < period]
                    
                    # 4. Check limits boundary
                    if len(requests_history) >= limit:
                        retry_after = int(period - (now - requests_history[0]))
                        response = RATE_LIMIT_EXCEEDED.create_response(request)
                        response['Retry-After'] = str(retry_after)
                        return response
                        
                    # 5. Record current request time
                    requests_history.append(now)
                    cache.set(cache_key, requests_history, period)
                    
                return view_func(self, request, *args, **kwargs)
            return _wrapped
        return decorator
    ```

### Step 2: Decorate API Resources
*   **File**: [reviewboard/webapi/resources/diff.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/diff.py)
*   **Changes**: Apply the custom decorator directly on resource endpoint handlers:
    ```python
    # Inside DiffResource class
    @throttle_anonymous_requests(limit=60, period=60)
    def get_list(self, request, *args, **kwargs):
        return super().get_list(request, *args, **kwargs)
    ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/webapi/tests/test_throttling.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/webapi/tests/test_throttling.py
    ```
*   **Test Cases to Add**:
    1.  `test_anonymous_request_throttled_at_limit`: Mocks anonymous request streams. Emits 60 quick GET calls to a throttled endpoint (HTTP 200). Emits the 61st call and asserts that the server rejects it with a `429 Too Many Requests` status and returns a `Retry-After` header.
