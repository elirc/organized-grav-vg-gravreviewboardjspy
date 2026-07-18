# Centerpiece Flow: Review Request Creation & Publishing

This module walks through the primary execution trace of Review Board: **Review Request Creation & Publishing**. We follow a slow-motion replay of how a click on the client propagates through Backbone models, hits the custom Django REST Resource endpoints, initiates database transactions, modifies the live reviewers counter fields, and finally triggers asynchronous signal side-effects.

---

## 🗺️ High-Level Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as Code Reviewer / Author
    participant View as unifiedBannerView.ts
    participant Model as reviewRequestEditorModel.ts
    participant Resource as review_request_draft.py (API)
    participant ModelRR as review_request.py (Django Model)
    participant ModelDraft as review_request_draft.py (Django Model)
    participant Signal as signals.py (Django Signals)

    User->>View: Clicks "Publish" Button
    View->>Model: publishDraft() called
    Model->>Resource: HTTP PUT /api/review-requests/{id}/draft/ (public=1)
    Resource->>ModelRR: publish(user, trivial) called
    ModelRR->>Signal: Sends review_request_publishing signal
    ModelRR->>ModelDraft: publish() called
    ModelDraft->>ModelDraft: copy_fields_to_request() (copy fields & register ChangeDescription)
    ModelDraft-->>ModelRR: Save main review request details
    ModelRR->>Signal: Sends review_request_published signal
    ModelRR->>ModelDraft: delete() (clean up draft singleton)
    Resource-->>User: HTTP 200 OK (with updated draft object)
```

---

## 🔍 Slow-Motion Request Trace

Let's dissect each step in the execution tree.

### Step 1: The Client-Side UI Trigger
*   **Triggered by**: Author clicks "Publish" in the review banner at the top of the review request page.
*   **Owner**: [unifiedBannerView.ts:L80-95](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/views/unifiedBannerView.ts)
*   **Annotated Code**:
    ```typescript
    // Inside UnifiedBannerView
    #onPublishClicked() {
        // Triggers the publication flow inside the editor coordinator model
        this.model.publishDraft(); 
    }
    ```
*   **Data in → out**:
    *   *Input*: Mouse click event.
    *   *Output*: Void function calling `.publishDraft()` on the bound `ReviewRequestEditor` instance.
*   **Why here, not elsewhere**: `UnifiedBannerView` is purely presentational; it gathers user intent and forwards state modifications to the domain model `ReviewRequestEditor` rather than calling the API directly.
*   **Fails if**: The banner is disabled (e.g. if the user doesn't have write permissions, the DOM button is not rendered or is deactivated).

---

### Step 2: Client Model Prepares API Request
*   **Triggered by**: `UnifiedBannerView` calling `.publishDraft()`.
*   **Owner**: [reviewRequestEditorModel.ts:L581-607](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/static/rb/js/reviews/models/reviewRequestEditorModel.ts)
*   **Annotated Code**:
    ```typescript
    async publishDraft(options: PublishDraftOptions = {}) {
        const reviewRequest = this.get('reviewRequest');

        try {
            // 1. Ensure a draft skeleton exists on the server
            await reviewRequest.draft.ensureCreated();

            // 2. Alert if changing ownership
            if (reviewRequest.attributes.links.submitter.title !==
                reviewRequest.draft.attributes.links.submitter.title) {
                const confirmed = confirm(_`Are you sure you want to change ownership?`);
                if (!confirmed) return;
            }

            // 3. Trigger Backbone sync PUT request
            await reviewRequest.draft.publish({
                trivial: options.trivial ? 1 : 0,
            });
            this.trigger('published');
        } catch (err) {
            this.trigger('publishError', err.message);
        }
    }
    ```
*   **Data in → out**:
    *   *Input*: `options = { trivial: false }`
    *   *Output*: HTTP PUT payload: `{ public: 1, trivial: 0 }` to endpoint `/api/review-requests/<id>/draft/`.
*   **Why here, not elsewhere**: `ReviewRequestEditor` acts as a central transaction coordinator on the client, managing dirty state flags (`editCount`), handling confirmation popups, and catching serialization failures.
*   **Bridge**: Comparable to a Redux Thunk action or a NestJS service layer function executing a synchronous transaction sequence before sending request payloads.

---

### Step 3: Backend REST Dispatcher Receives PUT Request
*   **Triggered by**: Client Backbone model saving with `{ public: 1 }`.
*   **Owner**: [review_request_draft.py:L487-523](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review_request_draft.py)
*   **Annotated Code**:
    ```python
    # Inside ReviewRequestDraftResource.update()
    def update(self, request, *args, **kwargs):
        # 1. Fetch ReviewRequest model by primary key
        review_request = resources.review_request.get_object(request, *args, **kwargs)
        
        # 2. Get active draft or raise DoesNotExist
        draft = review_request.get_draft()
        
        # 3. Assess write permissions
        if not self.has_modify_permissions(request, draft):
            return self.get_no_access_error(request)
            
        # ... [process and validate text fields branch, bugs_closed, depends_on] ...
    ```
*   **Data in → out**:
    *   *Input*: Django request object wrapping URL parameters and PUT body data `{ public: 1 }`.
    *   *Output*: Return value of the Django ORM publish routine.
*   **Why here, not elsewhere**: The REST Resource handles authentication, site configuration boundaries (LocalSites), parses query lists, and routes error codes (e.g. `COMMIT_ID_ALREADY_EXISTS`, `INVALID_FORM_DATA`) before modifying database state.

---

### Step 4: The Core Model Transaction Entrypoint
*   **Triggered by**: REST resource detecting `'public'` flag in PUT request body.
*   **Owner**: [review_request.py:L1798-1835](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py)
*   **Annotated Code**:
    ```python
    # Inside ReviewRequest.publish()
    def publish(self, user: User, trivial: bool = False, validate_fields: bool = True):
        if not self.is_mutable_by(user):
            raise PermissionError

        # Clear cached model attributes
        self.clear_local_caches()
        draft = self.get_draft()

        with log_timed(f'Publishing review request {self.pk}', logger=logger):
            # 1. Fire pre-publish hooks
            review_request_publishing.send(sender=self.__class__, user=user, review_request_draft=draft)

            # 2. Prevent N+1 counts corruption by decrementing active associations
            if self.public:
                self._decrement_reviewer_counts()

            # 3. Delegate field copy and draft publishing to draft model
            timestamp = timezone.now()
            if draft is not None:
                try:
                    changes = draft.publish(self, send_notification=False, user=user,
                                            validate_fields=validate_fields, timestamp=timestamp)
                except Exception:
                    if self.public:
                        self._increment_reviewer_counts()
                    raise

                # 4. Remove draft singleton from db
                draft.delete()
    ```
*   **Why here, not elsewhere**: `ReviewRequest` is the root model in this aggregate. It manages its own lifecycle states (`PENDING`, `DISCARDED`, `SUBMITTED`), clears local context caches, and guarantees count constraints are safely shifted before and after copy updates.
*   **Fails if**: The user doesn't own the request or lacks permission, raising a `PermissionError`.

---

### Step 5: Draft Model Propagates Changes & Creates Change Description
*   **Triggered by**: `ReviewRequest.publish()` calling `draft.publish()`.
*   **Owner**: [review_request_draft.py:L365-456](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request_draft.py)
*   **Annotated Code**:
    ```python
    # Inside ReviewRequestDraft.publish()
    def publish(self, review_request=None, user=None, trivial=False, ...):
        # 1. Check validation boundaries
        if validate_fields:
            if not (self.target_groups.exists() or self.target_people.exists()):
                raise PublishError(_('There must be at least one reviewer.'))
            if not review_request.summary.strip():
                raise PublishError(_('The draft must have a summary.'))

        # 2. Copy draft properties to the primary review request object
        self.copy_fields_to_request(review_request)

        # 3. Track diff revision history
        if self.diffset:
            self.diffset.history = review_request.diffset_history
            self.diffset.save()

        # 4. Finalize the ChangeDescription logging modified properties
        if self.changedesc:
            self.changedesc.user = user
            self.changedesc.public = True
            self.changedesc.save()
            review_request.changedescs.add(self.changedesc)

        # 5. Flush state to DB
        review_request.save()
    ```
*   **Data in → out**:
    *   *Input*: Associated `ReviewRequest` entity.
    *   *Output*: A saved `ChangeDescription` ORM model logging fields mutated (e.g. `{ summary: { old: 'X', new: 'Y' } }`).
*   **Why here, not elsewhere**: `ReviewRequestDraft` subclasses `BaseReviewRequestDetails`. It knows exactly which fields differ from the published instance and encapsulates the validation logic needed prior to public visibility.

---

### Step 6: Post-Publish Signals & Notifications
*   **Triggered by**: `ReviewRequestDraft.publish()` successfully exiting.
*   **Owner**: [review_request_draft.py:L527-532](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request_draft.py)
*   **Annotated Code**:
    ```python
    # Inside ReviewRequestDraft.publish()
    if send_notification:
        # Broadcast the signal to registered observers
        review_request_published.send(
            sender=type(review_request),
            user=user,
            review_request=review_request,
            trivial=trivial,
            changedesc=changedesc
        )
    ```
*   **Why here, not elsewhere**: Django signals decouple the primary transaction from external dependencies. Listeners inside `reviewboard/notifications/` hook into `review_request_published` to render mail templates and enqueue async email deliveries.
*   **Fails if**: Email servers are down (though this is typically isolated inside an async queue wrapper to prevent blocking the main HTTP request thread).

---

## 💬 Interview Playbook: System Walkthrough Script

When asked: *"Walk me through the most complex execution flow you worked on in your last project,"* use this script:

> "In my work on Review Board, the centerpiece execution flow is the **Review Request Publishing transaction**. 
>
> It begins on the frontend, where a TypeScript Backbone view captures the user's action and calls the coordination model. This initiates a PUT request containing a `{public: 1}` payload to our custom `ReviewRequestDraftResource` API controller. 
> 
> On the Django backend, rather than using DRF, we utilize a custom hierarchical resource wrapper. The resource validates permissions and routes the request to the `ReviewRequest` domain model. Because modifying active groups and reviewers alters real-time counters across the system, the model first decrements the live `CounterField` counts on related profiles to prevent database inconsistencies or N+1 query races. 
>
> Next, the core ORM execution logic is passed to the `ReviewRequestDraft` singleton, which copies modified fields, binds associated file attachments and diffsets, and populates a structured `ChangeDescription` object that records a formal change delta. 
>
> Once the main review request is successfully saved to the database, a Django signal `review_request_published` is dispatched. This triggers decoupled side-effects like generating structured HTML templates and dispatching asynchronous notification emails. Finally, the temporary draft model is garbage-collected from the DB, and the client receives a structured 200 OK JSON response containing the updated entity."

---

## 💡 Rosetta Bridge: Django Custom Resources vs JS Web Frameworks

To contextualize this architecture:

*   **REST API Layer**: Review Board's custom resource hierarchy (`WebAPIResource` subclassing) acts exactly like a **NestJS Controller** or an **Express Router paired with a Joi schema validation middleware**. It maps HTTP verbs directly to class methods (`create`, `update`, `delete`), declares parameter requirements (`fields`), handles serialization rules, and formats standard envelopes.
*   **Decoupled Side-Effects**: Django's **Signals** (`review_request_published.send(...)`) are identical in design to Node.js **EventEmitter** (`emitter.emit('published', data)`) or **RxJS BehaviorSubjects** that trigger async callbacks without coupling the core business flow to notification templates.
