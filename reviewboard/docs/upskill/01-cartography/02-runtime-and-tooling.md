# Runtime Environment & Developer Tooling

This module explores the runtime architecture, compile-time assets bundling, package managers, and testing rigs that coordinate the full-stack **Review Board** repository. It serves as your guide to setting up, testing, and debugging the application locally.

---

## 🛠️ The Full-Stack Tooling Stack

Review Board operates under a hybrid development model where front-end TS/JS compilation is orchestrated via Node workspaces, and back-end execution is governed by Django.

```
       [ Developer Terminal ]
          /              \
  [ NPM / Vite ]     [ Python Virtualenv ]
       |                      |
  (Front-End Assets)    (Django Dev Server)
       \                      /
        \                    /
         [ Compiled Assets /static/ ]
```

---

## 📦 Back-End Runtime & Package Management

### 1. Python Environment & Dependency Locking
*   **Package Manager**: `pip` paired with `pyproject.toml` and setup tools.
*   **Configuration File**: [pyproject.toml](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/pyproject.toml)
*   **Key Dependencies**:
    *   `Django >= 4.2, < 4.3` (The back-end web framework core)
    *   `Djblets` (Beanbag's shared core Django library providing REST WebAPIs, counter fields, extensions, and auth helpers)
    *   `Pygments` (Source code syntax highlighter for diffs)
    *   `pytest-django` (Backend unit-test orchestrator)

---

## 🎨 Front-End Asset Compilation & Pipeline

The modern frontend utilizes standard workspace configurations.

### 1. NPM Workspaces
*   **Configuration File**: `package.json` in root.
*   **Engine**: Bundles front-end assets via **Vite** and **Rollup**.
*   **Output Target**: Static resources are compiled and placed into `reviewboard/static/` under distinct subfolders for Backbone/TypeScript files.

### 2. Static File Pipelines
*   In production, Django is configured to use Django Pipeline (`django-pipeline`) or Webpack/Rollup static asset compilers.
*   In development, Vite serves hot modules. Running `npm run dev` starts the static compiler inside the workspace, compiling TypeScript and LESS stylesheets on the fly and writing them to the static outputs, where Django resolves them via standard static file search paths defined in [settings.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/settings.py).

---

## 🧪 Dual Testing Frameworks

Testing is separated by language stacks. You should be familiar with both test rigs.

### 1. Backend Python Unit Tests (`pytest`)
*   **Test Runner**: `pytest` or Django standard `manage.py test`.
*   **Configuration**: [pyproject.toml:L197-210](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/pyproject.toml#L197)
*   **Command**: `pytest reviewboard/reviews/tests/test_review_request.py`
*   **Key Library Features**:
    *   Django transactional test cases (`TestCase`).
    *   Custom database fixtures.
    *   `unittest.mock` for mocking third-party SCM client binaries.

### 2. Frontend JavaScript/TypeScript Unit Tests (`Jasmine`)
*   **Test Runner**: `Jasmine` running in browser/headless test setups.
*   **Configuration**: Specced inside JavaScript test bundles.
*   **Command**: Running spec pages via local server routes (e.g., `http://localhost:8080/jasmine/` under development setups) or executing headless tests inside Vite test rigs.

---

## 💡 Rosetta Translation Card

If you are coming from a modern JavaScript environment (e.g., NestJS, Next.js, Express), use this translation table to map familiar runtime tooling to their Python equivalents in Review Board:

| JS/TS Tooling | Python / Django Equivalent | Purpose in Review Board |
| :--- | :--- | :--- |
| `npm run dev` / `vite` | `python manage.py runserver` | Starts the backend development API server. |
| `package.json` | `pyproject.toml` | Declares project dependencies, tool configurations, and package builds. |
| `node_modules/` | `.venv/lib/site-packages/` | Target directories containing installed third-party library source codes. |
| `Jest` / `Vitest` | `pytest` | The primary backend test runner. |
| `webpack.config.js` | `django-pipeline` configurations | Orchestrates the consolidation, compression, and serving of CSS/JS static files. |
| `npm install` | `pip install -e .` | Installs the local package in editable development mode. |
