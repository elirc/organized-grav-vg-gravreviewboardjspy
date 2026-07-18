# Sprint 1: UI, Routing, and Simple Forms (JUS-01 to JUS-10)

Welcome to Sprint 1 of your onboarding journey! These introductory tasks are designed to get you comfortable with Django routing, views, Backbone models, and basic form validations.

---

## Junior User Story: JUS-01 - Hello World Endpoint

### 👤 Scenario & Onboarding Goal
*   **Context**: You need to configure a new diagnostic URL route that outputs a plain-text `"Hello World!"` message.
*   **What you will learn**: Django's URL dispatcher, view mapping, and simple HTTP response structures.
*   **Your Task**: Add a custom HTTP route `/hello/` that returns plain text.

### 📋 Requirements
- [ ] A request to `http://localhost:8080/hello/` must return an HTTP status of `200 OK`.
- [ ] The response body must be plain text containing exactly `"Hello World!"`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/urls.py` (Role: Register global URL endpoints)
- [ ] `reviewboard/views.py` (Role: Implement core view handlers)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open `reviewboard/views.py`**:
    At the bottom of the file, define a simple functional view:
    ```python
    from django.http import HttpResponse

    def hello_world_view(request):
        return HttpResponse("Hello World!", content_type="text/plain")
    ```
2.  **Open `reviewboard/urls.py`**:
    Import your new view and add it to the global `urlpatterns` patterns array:
    ```python
    from reviewboard.views import hello_world_view

    # Inside urlpatterns list
    url(r'^hello/$', hello_world_view, name='hello-world'),
    ```
3.  **Verify**: Run `pytest` or access `/hello/` in your local browser page.

---

## Junior User Story: JUS-02 - Repository Name Min Length

### 👤 Scenario & Onboarding Goal
*   **Context**: Users sometimes register repositories with single characters (like `a` or `1`), which makes dashboard tables confusing.
*   **What you will learn**: Core input validation rules on Django Forms.
*   **Your Task**: Prevent repository names shorter than 3 characters during creation.

### 📋 Requirements
- [ ] Submitting a repository name with fewer than 3 characters must fail form validation.
- [ ] Display the error: `"Repository name must be at least 3 characters long."` next to the form field.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/admin/forms.py` (Role: Manage repository configuration forms)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate Repository Form**:
    Find `RepositoryForm` in `reviewboard/admin/forms.py`.
2.  **Implement custom `clean_name`**:
    Add the validation method inside the form:
    ```python
    def clean_name(self):
        name = self.cleaned_data.get('name', '')
        if len(name.strip()) < 3:
            raise forms.ValidationError(
                'Repository name must be at least 3 characters long.'
            )
        return name
    ```

---

## Junior User Story: JUS-03 - Draft Header Badge

### 👤 Scenario & Onboarding Goal
*   **Context**: Developers need to easily know if they are looking at a mutable review request draft or the published version.
*   **What you will learn**: Basic Django templates conditional rendering.
*   **Your Task**: Display a visual warning badge on review request detail pages if a draft is active.

### 📋 Requirements
- [ ] Render a small yellow `<span>` badge with the text `"DRAFT"` next to the main review request ID header.
- [ ] The badge must only appear if the template context variable `draft` is present.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/reviews/review_request_box.html` (Role: Layout of review request details)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open the Template**:
    Locate the main heading element `<h1>` where the review request title is rendered.
2.  **Inject Conditional Badge HTML**:
    ```html
    <h1>
        Review Request #{{review_request.id}}
        {% if draft %}
            <span class="badge badge-warning" style="background-color: #ffd700; color: #000; padding: 2px 6px; font-size: 12px; border-radius: 4px; vertical-align: middle; margin-left: 8px;">DRAFT</span>
        {% endif %}
    </h1>
    ```

---

## Junior User Story: JUS-04 - Dashboard Empty State

### 👤 Scenario & Onboarding Goal
*   **Context**: When new developers log in, their dashboards are completely blank, which is intimidating.
*   **What you will learn**: Editing HTML templates and dynamic placeholder texts.
*   **Your Task**: Add an encouraging empty-state message.

### 📋 Requirements
- [ ] When the active dashboard review requests list is empty, display a customized guidance message.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/dashboard/dashboard.html` (Role: Dashboard grid interface)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Find the empty list conditional block**:
    Look for `{% if not review_requests %}` or similar loop blocks.
2.  **Insert empty-state placeholder template**:
    ```html
    <div class="empty-dashboard-placeholder" style="text-align: center; padding: 40px; color: #666;">
        <h3>No review requests found!</h3>
        <p>Click "New Review Request" in the top bar to upload your first diff and invite peers for feedback.</p>
    </div>
    ```

---

## Junior User Story: JUS-05 - Ship It Click Logging

### 👤 Scenario & Onboarding Goal
*   **Context**: We need to debug issues where users complain they clicked "Ship It!" but it was not saved correctly.
*   **What you will learn**: JavaScript Backbone model event listeners and browser console logging.
*   **Your Task**: Log a debug message in the browser console when the user clicks the "Ship It!" checkbox.

### 📋 Requirements
- [ ] When the "Ship It!" checkbox transitions to checked, log `"User toggled Ship It! checkbox"` to `console.log`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/reviews/views/reviewFormView.js` (Role: Handle review submission views)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate DOM Event Map**:
    Find the `events` map in `reviewFormView.js`:
    ```javascript
    events: {
        'change #id_ship_it': '_onShipItChanged',
    }
    ```
2.  **Define view handler method**:
    ```javascript
    _onShipItChanged: function(e) {
        const isChecked = $(e.target).is(':checked');
        console.log("User toggled Ship It! checkbox. Current state: " + isChecked);
    }
    ```

---

## Junior User Story: JUS-06 - Trailing Whitespaces Sanitization

### 👤 Scenario & Onboarding Goal
*   **Context**: Review request summaries often carry leading or trailing whitespace, causing misaligned layouts on tables.
*   **What you will learn**: String mutations inside Django model save overrides.
*   **Your Task**: Strip trailing spaces from review request summaries.

### 📋 Requirements
- [ ] Saving a review request must automatically strip trailing and leading spaces from its `summary` string.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/reviews/models/review_request.py` (Role: Core database models)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate the `save()` override**:
    Open the file and find the `save` method in `ReviewRequest`.
2.  **Add stripping logic**:
    ```python
    def save(self, *args, **kwargs):
        if self.summary:
            self.summary = self.summary.strip()
        super(ReviewRequest, self).save(*args, **kwargs)
    ```

---

## Junior User Story: JUS-07 - Comment Area Placeholder

### 👤 Scenario & Onboarding Goal
*   **Context**: New review participants are confused about what to write in the feedback text area.
*   **What you will learn**: Standard HTML textarea attributes.
*   **Your Task**: Add a helpful placeholder text inside comment dialogs.

### 📋 Requirements
- [ ] Comment input boxes must display: `"Type your peer feedback here. Use markdown for styling."` when empty.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/reviews/views/commentDialogView.js` (Role: Render popup comment forms)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Find the text area template element inside the render loop**:
    Look for where the `<textarea>` input is drawn.
2.  **Configure placeholder attributes**:
    ```javascript
    const $textarea = $('<textarea>')
        .attr('placeholder', 'Type your peer feedback here. Use markdown for styling.')
        .addClass('comment-text-input');
    ```

---

## Junior User Story: JUS-08 - Expose User Email Profile

### 👤 Scenario & Onboarding Goal
*   **Context**: Integrations need access to developer emails via the user profiles API.
*   **What you will learn**: Adding primitive fields to WebAPI serialization structures.
*   **Your Task**: Expose user email addresses in API payloads.

### 📋 Requirements
- [ ] API responses returned by the user resource `/api/users/{username}/` must contain an `'email'` key.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/webapi/resources/user.py` (Role: Serialize User data models)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Expose field mapping**:
    Find the `fields` dictionary on `UserResource` and append:
    ```python
    fields = {
        # ... existing fields
        'email': {
            'type': str,
            'description': "The user's primary email address.",
        },
    }
    ```
2.  **Map value serialization**:
    Inside the serializing loop mapping, make sure `email` returns `obj.email`.

---

## Junior User Story: JUS-09 - Avatar Size Validator

### 👤 Scenario & Onboarding Goal
*   **Context**: Users upload high-resolution profile avatars (exceeding 10MB), slowing down page renders.
*   **What you will learn**: File size validation on upload forms.
*   **Your Task**: Reject profile pictures larger than 1MB.

### 📋 Requirements
- [ ] Profile photo upload form must fail validation if the file size exceeds `1,048,576 bytes` (1MB).
- [ ] Output: `"Profile avatars cannot exceed 1MB in size."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/forms.py` (Role: User settings update forms)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Find Avatar Field validation**:
    Under the avatar field `clean_avatar` method:
    ```python
    def clean_avatar(self):
        avatar = self.cleaned_data.get('avatar')
        if avatar:
            if avatar.size > 1024 * 1024:
                raise forms.ValidationError(
                    'Profile avatars cannot exceed 1MB in size.'
                )
        return avatar
    ```

---

## Junior User Story: JUS-10 - Disposable Email Domain Log

### 👤 Scenario & Onboarding Goal
*   **Context**: Spam bots register accounts using temporary disposable domains (like `mailinator.com`), creating dead profiles.
*   **What you will learn**: Basic email string operations and Python logger utility calls.
*   **Your Task**: Log a warning when temporary email domains are used.

### 📋 Requirements
- [ ] Triage email domain on sign-up. If it matches list patterns (e.g. `mailinator.com`), log a warning message.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/views.py` (Role: New user registrations)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open User Registration views**:
    Find the registration save code.
2.  **Add log scanner check**:
    ```python
    import logging
    logger = logging.getLogger(__name__)

    # Inside registration handler
    email = form.cleaned_data.get('email', '')
    if email and '@' in email:
        domain = email.split('@')[-1].lower()
        if domain in ('mailinator.com', 'trashmail.com', 'tempmail.com'):
            logger.warning(
                f"Disposable domain registration attempt detected: {email}"
            )
    ```
