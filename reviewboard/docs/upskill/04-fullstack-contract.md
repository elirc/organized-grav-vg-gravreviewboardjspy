# The Full-Stack Boundary & Serialization Contract

This module explores the interface between the client-side Backbone.js/TypeScript models and the backend Django custom API resources. We detail how data flows across HTTP, examine the serialized JSON contracts, and analyze the type-safety gaps present at this boundary.

---

## 🔌 The Backbone ↔ WebAPIResource Boundary

The communication between the frontend and the backend is orchestrated via HTTP AJAX requests. The frontend coordinates state changes via Backbone models, which call Backbone's synchronization layer, resolving to AJAX calls targeting Review Board's custom API resources.

```
[ Backbone Model ] ---> [ Backbone.sync / jQuery.ajax ] ---> [ HTTP PUT/POST ] ---> [ WebAPIResource Base Resource ]
```

### 1. The Sync Lifecycle
*   **Frontend**: When `model.save()` is executed on a client model (e.g. `ReviewRequestDraft`), Backbone serializes the model attributes into a standard JSON payload and executes a jQuery-backed AJAX request.
*   **Backend**: `WebAPIResource` intercepts the HTTP call. Django handles route dispatching, validates parameters via `@webapi_request_fields`, and processes mutations inside class methods (like `update()` or `create()`).
*   **Response**: The resource serializes the updated ORM model using its `serialize_object()` configuration and returns a structured JSON payload wrapper, which Backbone parses to update local state attributes.

---

## 📝 The Serialized JSON Contract

Let's examine the exact data exchange contract during the publication of a review request draft:

### 1. HTTP Request (Client to Backend)
*   **Endpoint**: `PUT /api/review-requests/123/draft/`
*   **Content-Type**: `application/x-www-form-urlencoded` or `application/json`
*   **Request Payload**:
    ```json
    {
      "public": 1,
      "trivial": 0,
      "summary": "Implement active database counter optimizations",
      "description": "This changes comment state calculations to use atomic increments.",
      "target_groups": "backend-team, platform-engineers",
      "target_people": "superreviewer, leadengineer"
    }
    ```

### 2. HTTP Response (Backend to Client)
*   **HTTP Status**: `200 OK`
*   **Content-Type**: `application/json`
*   **Response Envelope**:
    ```json
    {
      "stat": "ok",
      "draft": {
        "id": 456,
        "summary": "Implement active database counter optimizations",
        "description": "This changes comment state calculations to use atomic increments.",
        "branch": "",
        "bugs_closed": [],
        "extra_data": {},
        "last_updated": "2026-05-18T23:25:22Z",
        "links": {
          "self": {
            "href": "/api/review-requests/123/draft/",
            "method": "GET"
          },
          "review_request": {
            "href": "/api/review-requests/123/",
            "method": "GET"
          }
        }
      }
    }
    ```

---

## ⚠️ The Type-Safety Gap: Schema Drift Risks

Because Review Board does not use automated API type generators (like OpenAPI/Swagger-to-TypeScript, tRPC, or Protocol Buffers), the type definitions are maintained independently on both stacks. This architecture introduces potential risks of **Schema Drift**.

### How Schema Drift Happens
```
[ Django model modifies text field to JSONField ] 
                      |
             (No compile-time warning)
                      |
[ Backbone model still expects string / parsing fails at runtime ]
```

1.  **Field Mutated on Backend**: If an engineer modifies a backend resource field from a String to an Object inside `review_request_draft.py`, the Python compiler will pass.
2.  **No Automatic Frontend Update**: Since Backbone TypeScript typings in `reviewRequestEditorModel.ts` are declared as manual interface definitions, no build-time warnings are triggered.
3.  **Silent Runtime Failure**: When the client receives the updated JSON payload, jQuery parses it successfully, but Backbone or template rendering layers will crash when expecting string attributes, leading to bugs.

---

## 🛡️ Mitigation Strategies

Review Board mitigates these type-safety gaps using three architectural strategies:

### 1. Strict Decorator Validation
Every backend API resource uses `@webapi_request_fields` to validate input types strictly at the HTTP boundaries before passing payloads to models. This prevents corrupt data from reaching the database.

### 2. Standardized Backbone Models
Client-side Backbone model classes mirror backend models. Developers must manually update client interfaces to keep them in sync with backend resource changes:
```typescript
// Inside reviewRequestEditorModel.ts
export interface ReviewRequestDraftAttributes {
    summary: string;
    description: string;
    targetGroups: string[];
    // TypeScript typing acts as a manual schema guard
}
```

### 3. Integrated API Integration Tests
API endpoints are thoroughly validated by Python unit tests (`reviewboard/webapi/tests/`). These tests perform mock requests, asserting that all returned JSON keys and value types strictly match expected structures, catching drift during continuous integration (CI).
