# Fast-Track Guide: Your First Weekend Win

This module is designed to get you up and running with a functional understanding of Review Board within 30 minutes. We focus on securing a localized environment, establishing a clear code-reading order, and executing a safe change that validates your setup.

---

## 🛠️ Verification vs. Inference: Local Environment Setup

We separate verified codebase settings from inferred commands depending on your target development stack.

### 1. Python Backend Dependencies
*   **Verified**: Review Board uses `pyproject.toml` with `buildthings` as its build backend and has optional packages for elasticsearch, mysql, postgres, saml, and s3. Python `>=3.9` is required.
*   **Inferred Setup Commands**:
    ```bash
    # Create and activate a Python virtual environment
    python -m venv .venv
    .venv\Scripts\activate

    # Install the core and dev requirements
    pip install -e .
    pip install -r dev-requirements.txt
    ```

### 2. JavaScript/TypeScript Frontend Dependencies
*   **Verified**: Root `package.json` configures NPM Workspaces (`workspaces: ["reviewboard", ".npm-workspaces/*"]`). Vite (`vite.config.mjs`), Rollup (`rollup.config.mjs`), and Storybook (`.storybook`) are used.
*   **Inferred Setup Commands**:
    ```bash
    # Install dependencies across all npm workspaces
    npm install

    # Start Storybook for client component dev
    npm run storybook
    ```

---

## 🔍 The Best Execution Flow to Trace First

The single best flow to trace is the **Review Request Publishing flow** located at the intersection of client views and backend API resources.

1.  **Trigger**: The user clicks "Publish" on a draft review request in the browser.
2.  **Frontend Entrypoint**: [unifiedBannerView.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/views/unifiedBannerView.ts) handles the click action and calls `.publish()` on [reviewRequestEditorModel.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts).
3.  **API Call**: The model triggers a HTTP `PUT` request to `/api/review-requests/{id}/draft/`.
4.  **Backend Dispatcher**: [review_request_draft.py:L210](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py) receives the PUT request inside `ReviewRequestDraftResource.update()`.
5.  **ORM Persistence**: The draft resource updates status and copies details to the main `ReviewRequest` object.
6.  **Signal Side-Effect**: The backend emits the `review_request_published` signal, which triggers email notifications inside `reviewboard/notifications/email/`.

---

## 📚 The First 10 Files to Open in Order

To understand this codebase systematically, open these files in the following exact sequence:

1.  [pyproject.toml](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/pyproject.toml) — Inspect metadata, build settings, and test configuration.
2.  [reviewboard/settings.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/settings.py) — Understand middleware lists, site config loaders, and caching engine wrappers.
3.  [reviewboard/urls.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/urls.py) — View the root routing structure.
4.  [reviewboard/reviews/models/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py) — Inspect fields, custom properties, and permissions methods.
5.  [reviewboard/webapi/resources/root.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/root.py) — Study the entry-point resource mapping out the API.
6.  [reviewboard/webapi/resources/review_request.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request.py) — Inspect CRUD overrides (`get_queryset`, `create`, `has_access_permissions`).
7.  [reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts) — Trace frontend draft modification state.
8.  [reviewboard/static/rb/js/reviews/views/reviewRequestEditorView.ts](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/views/reviewRequestEditorView.ts) — Examine how change fields are mounted and bounded.
9.  [reviewboard/notifications/email/backend.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/notifications/email/backend.py) — Observe how transaction signals convert to async emails.
10. [reviewboard/extensions/hooks.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py) — Study the hooks pattern making Review Board incredibly modular.

---

## ⚡ Your First Safe Change: Customize the Review Request Summary Length

Let's execute a minor, safe modification to understand the cycle of changing constraints.

### The Code Change
In [reviewboard/reviews/models/base_review_request_details.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/base_review_request_details.py):
The variable `MAX_SUMMARY_LENGTH = 300` controls the CharField max length constraints for review request summaries.
Try modifying this to `350` to support slightly longer summaries.

```diff
-MAX_SUMMARY_LENGTH = 300
+MAX_SUMMARY_LENGTH = 350
```

### The Test to Run
Validate this change by running the unit tests targeting the review request model validation:

```bash
# Run Django backend tests for the reviews app using pytest
pytest reviewboard/reviews/tests/test_review_request.py
```

---

## 🗣️ Teach-Back Exercise

Explain this codebase to another engineer in 90 seconds using this structure:
1.  **Architecture**: Review Board uses a decoupled, hybrid architecture. The UI is built using Backbone.js and TypeScript, serving dynamic interactions. The backend is a Django 4.2 framework.
2.  **API Gaps**: Instead of Django REST Framework (DRF), it uses `djblets.webapi` resources. This relies on declarative resource hierarchies mapping strictly to Django models.
3.  **SCM Boundaries**: It uses a dedicated `scmtools` abstraction layer to connect to Perforce, Git, and SVN, which prevents domain code from leaking SCM-specific API calls.

---

## ⚠️ What This Fast-Track Skips

To keep this sprint under 30 minutes, we deliberately bypassed:
*   Configuring production storage engines (like AWS S3) and setting up Haystack indexers.
*   Building compiled static media and translating `.po` internationalization files via internal scripts.
*   Customizing extension hooks, configuring OAuth2 providers, or diving into treesitter parsers inside diff viewers.
These elements are tackled inside deep-dive files `05-architecture/` and `07-quality/`.
