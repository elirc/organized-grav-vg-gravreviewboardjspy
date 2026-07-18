# Testing Matrix & Debugging Recipes

This module details the backend and frontend testing platforms in **Review Board** and provides a set of practical recipes for debugging backend Python code and frontend TypeScript/Backbone components.

---

## 🧪 The Dual Testing Matrix

Review Board maintains separate test rigs to validate backend business logic and frontend client interactions.

### 1. Backend Testing Rig (`pytest`)
*   **Location**: Backend test suites reside in `tests/` subfolders within their respective app packages (e.g. `reviewboard/reviews/tests/`).
*   **Execution Commands**:
    *   *Run all tests*:
        ```bash
        pytest
        ```
    *   *Run specific test file*:
        ```bash
        pytest reviewboard/reviews/tests/test_review_request.py
        ```
    *   *Run a single test method*:
        ```bash
        pytest reviewboard/reviews/tests/test_review_request.py::ReviewRequestTests::test_publish
        ```
*   **Core Concepts**:
    *   `pytest-django` automatically manages a separate test database, applying migrations and rolling back database writes after each test method completes to ensure isolation.
    *   Utilizes `unittest.mock` to mock network calls, hosting provider API connections, and local SCM binary executions.

### 2. Frontend Testing Rig (`Jasmine`)
*   **Location**: JavaScript/TypeScript specifications reside in static test folders (e.g., `reviewboard/static/rb/js/reviews/views/tests/`).
*   **Execution**:
    *   Under development, running the Jasmine server maps unit tests to browser endpoints (e.g., `http://localhost:8080/jasmine/`). Opening this page in your browser compiles the frontend specs and executes them in real-time, providing immediate visual coverage readouts.

---

## 🛠️ Backend Debugging Recipes

Use these recipes to inspect and trace Python execution paths on the Django backend:

### Recipe 1: Tracing with Interactive Breakpoints (`pdb`)
To pause backend execution during a request and inspect the local scope variables interactively:
1.  Insert the following line inside your target function (e.g. inside `ReviewRequestDraftResource.update`):
    ```python
    import pdb; pdb.set_trace()
    ```
2.  Trigger the API request (e.g., click "Publish" in the web browser or execute an API client script).
3.  The Django development server process will pause immediately, dropping you into the `pdb` command line.
4.  *Key pdb Commands*:
    *   `n` (next line)
    *   `s` (step into function)
    *   `c` (continue execution)
    *   `p variable_name` (print value of variable)
    *   `l` (list surrounding code lines)

### Recipe 2: The Django Interactive Shell
To test complex database query behaviors, prefetching models, or trigger properties interactively without running the local server:
1.  Open the interactive shell:
    ```bash
    python manage.py shell
    ```
2.  Import models and execute operations:
    ```python
    from reviewboard.reviews.models import ReviewRequest
    # Fetch a target request
    rr = ReviewRequest.objects.get(pk=1)
    # Trigger properties and inspect states
    print(rr.approved)
    print(rr.get_draft())
    ```

---

## 🎨 Frontend Debugging Recipes

Use these recipes to trace client-side Backbone models and TypeScript views:

### Recipe 1: Tracing Backbone Model Events
Since Backbone coordinates state updates through event emissions, you can log every event a model receives:
1.  Open your browser's Developer Tools Console (`F12`).
2.  Fetch the active editor model from the page manager:
    ```javascript
    const editor = RB.PageManager.getPage().model;
    ```
3.  Listen to all events and log them to the console:
    ```javascript
    editor.on('all', (eventName, ...args) => {
        console.log(`[Backbone Event] ${eventName}`, args);
    });
    ```
4.  Perform actions in the UI. Every model modification, change trigger, and sync payload will print in the console in real-time.

### Recipe 2: Setting up Client Breakpoints (`debugger;`)
To inspect state changes in client-side TypeScript views:
1.  Add a `debugger;` statement inside a Backbone view method:
    ```typescript
    #onPublishClicked() {
        debugger; // Browser will pause execution here if Developer Tools are open
        this.model.publishDraft();
    }
    ```
2.  Open browser Developer Tools, trigger the click, and inspect the local scope closure variables, call stacks, and current state of `this`.
