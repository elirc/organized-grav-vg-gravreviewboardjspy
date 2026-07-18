# Data Isolation, Authorization & Side Effects

This module explores the data security models, multi-tenant isolation boundaries, and asynchronous side-effects of **Review Board**. We detail how queries are isolated across environments, how API keys and OAuth scopes are authorized, and how side-effects are decoupled from the main HTTP thread.

---

## 🔒 1. LocalSite Isolation (Multi-Tenancy Scoping)

Review Board supports multi-tenant isolation within a single running instance through the **LocalSite** model.

```
[ Incoming Request ] ---> [ LocalSite Middleware / URL Path Check ]
                                   |
                  [ Query Filter: Q(local_site=site) ]
                                   |
                [ Database: Returns Scoped Entities Only ]
```

### Scoping Strategy
*   **The Foreign Key Boundary**: Core models—such as `ReviewRequest`, `Repository`, `Group`, and `UserProfile`—carry an optional `local_site` foreign key linking to a `LocalSite` instance.
*   **Automatic Query Isolation**: In-house controllers and manager objects (e.g. `c:\Users\Owner\Desktop\gravreviewboardjspy\reviewboard\reviewboard\site\models\localsite.py`) enforce that all queries are scoped by the active local site context parsed from the URL path.
*   **Access Violations**: If a user attempts to access an ID that exists in the database but belongs to a `LocalSite` they are not associated with, the API immediately raises a `DOES_NOT_EXIST` error rather than a `PERMISSION_DENIED` to prevent unauthorized resource enumeration.

---

## 🔑 2. Web API Authentication & OAuth

Review Board supports multiple authentication vectors:

```
                  [ API Request ]
                  /      |      \
     [ Django Session ]  |  [ OAuth2 Token ]
                         |
                 [ Custom API Token ]
```

### A. Django Web Sessions
*   Used by the client-side Backbone application. Uses standard Django session cookies and CSRF tokens checked at the HTTP boundary.

### B. Custom API Tokens (`WebAPIToken`)
*   Allows scripts and developers to generate long-lived API keys.
*   **Repository Location**: [api_token.py](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/api_token.py)
*   **Access Scopes**: Tokens can be limited to read-only access or scoped to specific resources, minimizing the security risk if a key is compromised.

### C. OAuth2 Integration
*   Review Board implements a full OAuth2 provider stack using `oauth_app.py` and `oauth_token.py` (located in [reviewboard/webapi/resources/](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/)).
*   Allows third-party systems to request authorization scopes (such as `root:read` or `reviews:write`) on behalf of users, using standard Bearer Token validation.

---

## ⚡ 3. Asynchronous Transactional Side Effects

To ensure quick response times, Review Board isolates heavy transactional side-effects from the main HTTP request-response thread using decoupled receivers.

```
[ PUT /draft/ public=1 ] ---> [ Save Transaction ] ---> [ Emit Signal ]
                                                             |
                                                    [ Async Receivers ]
                                                    /        |        \
                                            [ Email ]   [ Webhooks ]  [ Search ]
```

### Key Side-Effect Lifecycles

#### A. Email Notifications
*   *Receiver*: `review_request_published` signal listeners.
*   *File Path*: `reviewboard/notifications/email/backend.py`
*   *Execution*: When a review request is published, a receiver compiles the email templates, structures the HTML/plain text deltas, and passes the payload to an asynchronous email sender.

#### B. Repository Webhooks
*   *Receiver*: Signal hooks capture publication and closure events.
*   *Execution*: Spawns background HTTP requests to notify SCM hosting providers (such as GitHub, GitLab, or Bitbucket) of status changes, verifying commits and updating pull request hooks.

#### C. Search Indexing
*   *Receiver*: Signals capture model save and delete events.
*   *Execution*: Updates search engine indices (like Elasticsearch or local search caches) in the background, keeping indices synchronized without introducing database blocking time to the user.
