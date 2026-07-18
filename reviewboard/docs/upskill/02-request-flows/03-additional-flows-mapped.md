# Additional Request Flows Mapped

This module maps three additional core execution flows in Review Board: **Diff Uploading & Processing**, **Review Submission & Publishing**, and the **Extension Hook Lifecycle**. Each flow includes step-by-step traces, key database modifications, and engineering insights.

---

## Flow 3: Diff Uploading & Processing Flow

This flow handles what happens when a user uploads a new diff file (e.g. `rbt post` from the command line or dragging a patch file to the UI).

### 🗺️ Trace Table
| Step | Action | Source File & Line | Details |
| :--- | :--- | :--- | :--- |
| **1** | Client uploads raw patch | Client POST payload | Sends boundary form-data with the diff file, repository ID, and optional base path. |
| **2** | API Controller capture | [diff.py:L130-180](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/diff.py) | `DiffResource.create()` intercepts the request, validates repository attachments, and manages file buffers. |
| **3** | DB Record Init | [diffset.py:L110](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/models/diffset.py) | Calls `DiffSet.objects.create_from_data(...)` which initiates transaction locks. |
| **4** | Parse Diff Chunks | [parser.py:L200](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/parser.py) | `DiffParser` dissects the uploaded diff file into file-level modifications and counts lines added/deleted. |
| **5** | Myers Diffing Match | [myersdiff.py:L80](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/myersdiff.py) | Computes precise intra-line diff highlights using Myers algorithm opcode generation. |
| **6** | DB File Persistence | [filediff.py:L150](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/diffviewer/models/filediff.py) | Creates `FileDiff` and `DiffSet` records tied back to the primary review request. |

### 🛠️ Key Database Mutations
*   **Insert**: `diffviewer_diffset` represents the revision envelope.
*   **Insert**: `diffviewer_filediff` (one record for each modified file in the diff).
*   **Update**: Increments `revision` count on the review request's diff history.

---

## Flow 4: Review Submission & Publishing Flow

This flow handles what happens when a reviewer completes a review (which might contain multiple comments) and publishes it to the team.

### 🗺️ Trace Table
| Step | Action | Source File & Line | Details |
| :--- | :--- | :--- | :--- |
| **1** | Client clicks "Publish Review" | Client model save | Backbone model sends PUT request with `{ public: true }` to `/api/review-requests/{id}/reviews/{review_id}/`. |
| **2** | REST API routing | [review.py:L120](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/webapi/resources/review.py) | `ReviewResource.update()` checks authorization permissions and determines publication flags. |
| **3** | Core Model Publish | [review.py:L433](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review.py) | Calls `Review.publish()`. This checks for mutable states and copies comments from draft arrays. |
| **4** | Issue Activation | [review.py:L455](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review.py) | Converts all draft comments flagging `issue_opened=True` to active `BaseComment.OPEN` status. |
| **5** | Signal Broadcast | [signals.py:L45](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/signals.py) | Fires `review_published.send(review=self)`. Decoupled notification tasks handle email rendering. |
| **6** | Clean Drafts | [review.py:L480](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review.py) | Marks `public=True` on the primary review object, causing draft queries to resolve to null. |

### 🛠️ Key Database Mutations
*   **Update**: `reviews_review.public = True`
*   **Update**: Updates `reviews_review.timestamp = timezone.now()` to synchronize timeline activities.
*   **Update**: Modifies `reviews_comment.issue_status` to `'O'` (Open) for comments opening issues.

---

## Flow 5: Extension Hook Lifecycle Flow

This flow trace explains how Review Board allows third-party extensions to hook into request-response pipelines (like adding a custom review validator or modifying API responses).

```
[ Extension Load ] -> [ Hook Registration ] -> [ Event Trigger ] -> [ Hook Intercept ]
```

### 🗺️ Trace Table
| Step | Action | Source File & Line | Details |
| :--- | :--- | :--- | :--- |
| **1** | Extension Initialization | [base.py:L50](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/base.py) | `ExtensionManager` loads external modules, calling the extension's `.initialize()` method. |
| **2** | Register Custom Hook | [hooks.py:L40](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py) | Extension instantiates a hook (e.g. `ReviewRequestApprovalHook(self, callback_func)`). |
| **3** | Hook Registration binding | [hooks.py:L110](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py) | The hook class automatically appends the custom callback to `ExtensionHook.hooks` registries. |
| **4** | Trigger Core Action | [review_request.py:L950](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/reviews/models/review_request.py) | A review request publishing action runs, querying: `is_approved = review_request.approved`. |
| **5** | Execute Hook Callback | [hooks.py:L200](file:///c:/Users/Owner/Desktop/gravreviewboardjspy/reviewboard/reviewboard/extensions/hooks.py) | `ReviewRequestApprovalHook.execute()` loops through all bound hook instances. |
| **6** | Return Verdict | Ext callback code | Hook returns custom verdict: `(True, None)` or `(False, "Failed compliance checks")`, blocking or allowing publish. |

---

## 💬 Interview Playbook: "Microkernel & Plugin Architecture"

If an interviewer asks: *"How do you design a system to be extensible by third-party developers without letting them corrupt core business layers?"*

> "In Review Board, we implement a **Microkernel and Extension Hook design pattern**. Instead of allowing third-party extensions to subclass and override core models or controllers directly, we expose declarative, lifecycle-bound **Extension Hooks**.
>
> During startup, the `ExtensionManager` dynamically loads registered modules. When an extension instantiates a hook—for example, a `ReviewRequestApprovalHook`—that class automatically registers its custom callback with a centralized static registry. 
> 
> During core lifecycle transactions, such as publishing a review request, the model queries the registered hooks. The transaction iterates through the callbacks, gathering security or compliance verdicts. If any hook returns a rejection, the transaction is safely rolled back before any DB writes are committed. This cleanly separates the core database state from pluggable custom validations, offering robust stability and infinite extensibility."
