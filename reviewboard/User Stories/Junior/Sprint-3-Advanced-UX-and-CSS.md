# Sprint 3: Advanced UX, CSS, and Client Views (JUS-21 to JUS-30)

Welcome to Sprint 3! These tasks focus on polished UI styling, CSS classes, client view states, and simple data aggregations.

---

## Junior User Story: JUS-21 - Token Revocation Info Logging

### 👤 Scenario & Onboarding Goal
*   **Context**: Security teams need to track when API keys are disabled, but standard models do not log simple revoke actions.
*   **What you will learn**: Python logging modules and Django model deletions.
*   **Your Task**: Log a tracking entry when tokens are revoked.

### 📋 Requirements
- [ ] Log an info level audit message: `"User {username} revoked API token ID {id}"` when a token is deleted.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/webapi/resources/api_token.py` (Role: API Token endpoints)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate deletion handler**:
    Find the `delete()` method inside `WebAPITokenResource`.
2.  **Add log trigger**:
    ```python
    import logging
    logger = logging.getLogger(__name__)

    # Inside delete() after successful delete transaction
    logger.info(f"User {request.user.username} revoked API token ID {token.id}")
    ```

---

## Junior User Story: JUS-22 - Prevent Empty Target Groups

### 👤 Scenario & Onboarding Goal
*   **Context**: Users publish review requests without assigning target reviewers or groups, creating orphaned requests.
*   **What you will learn**: Core form cleaning and validation array check patterns in Django.
*   **Your Task**: Require at least one reviewer target.

### 📋 Requirements
- [ ] Ensure that both `target_people` and `target_groups` are not simultaneously empty when updating drafts.
- [ ] Output: `"Review requests require at least one target reviewer or group assigned."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/reviews/forms.py` or drafts validators (Role: Forms validation validation)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Define Clean method check rules**:
    Inside the draft update validator:
    ```python
    def clean(self):
        cleaned_data = super(ReviewRequestForm, self).clean()
        people = cleaned_data.get('target_people', [])
        groups = cleaned_data.get('target_groups', [])
        if not people and not groups:
            raise forms.ValidationError(
                'Review requests require at least one target reviewer or group assigned.'
            )
        return cleaned_data
    ```

---

## Junior User Story: JUS-23 - Repository Icon Dashboard

### 👤 Scenario & Onboarding Goal
*   **Context**: Review lists contain mixtures of SCM systems (Git, SVN, etc.), making it hard to see code origins at a glance.
*   **What you will learn**: Basic icon bindings inside templates.
*   **Your Task**: Display an icon indicator for repository SCM types.

### 📋 Requirements
- [ ] Show SCM type indicators (e.g. Git logo, SVN logo, etc.) next to repository names in row details.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/dashboard/dashboard_row.html` (Role: Renders row rows)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Configure matching mappings inside template variables**:
    ```html
    <span class="repo-type-badge">
        {% if row.repository.tool.name|lower == "git" %}
            <i class="fa fa-git"></i>
        {% elif row.repository.tool.name|lower == "subversion" %}
            <i class="fa fa-code-fork"></i>
        {% endif %}
        {{row.repository.name}}
    </span>
    ```

---

## Junior User Story: JUS-24 - Blank Diff Description Placeholders

### 👤 Scenario & Onboarding Goal
*   **Context**: Authors leave diff upload description notes blank, leaving reviewers without context.
*   **What you will learn**: Simple default text fallbacks inside HTML templates.
*   **Your Task**: Display a default placeholder string when diff descriptions are blank.

### 📋 Requirements
- [ ] If a `DiffSet` has an empty description field, display: `"No revision description notes provided."` in italics.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/reviews/review_request_box.html` (Role: Layout panels)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add template conditionals**:
    ```html
    <div class="diffset-description">
        {% if diffset.description %}
            {{diffset.description}}
        {% else %}
            <span style="color: #888; font-style: italic;">No revision description notes provided.</span>
        {% endif %}
    </div>
    ```

---

## Junior User Story: JUS-25 - Password Strength Minimum

### 👤 Scenario & Onboarding Goal
*   **Context**: We need to block insecure, short passwords (like `123`) from being used during account registration.
*   **What you will learn**: Standard Django form password validators.
*   **Your Task**: Enforce an 8-character password length limit.

### 📋 Requirements
- [ ] Registration passwords must be at least 8 characters long.
- [ ] Output: `"Password must contain at least 8 characters."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/forms.py` (Role: Registration signup validation forms)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Enforce cleaning in Form field**:
    Find `RegistrationForm.clean_password` field checks:
    ```python
    def clean_password(self):
        password = self.cleaned_data.get('password', '')
        if len(password) < 8:
            raise forms.ValidationError('Password must contain at least 8 characters.')
        return password
    ```

---

## Junior User Story: JUS-26 - Reviewer Count Helper

### 👤 Scenario & Onboarding Goal
*   **Context**: Code reviewers want to know how many peers have reviewed a request.
*   **What you will learn**: Exposing Python helper properties on models.
*   **Your Task**: Create a simple property counting total reviewers.

### 📋 Requirements
- [ ] Implement a python model property `reviewer_count` that yields the total count of distinct users in the target assignments.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/reviews/models/review_request.py` (Role: Request models)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add lazy/property helper method**:
    ```python
    @property
    def reviewer_count(self) -> int:
        """Return total count of assigned reviewers."""
        return self.target_people.count()
    ```

---

## Junior User Story: JUS-27 - Extension Deprecated Badge

### 👤 Scenario & Onboarding Goal
*   **Context**: Administrators need to see if a installed plugin extension is deprecated so they can plan upgrades.
*   **What you will learn**: Dynamic class formatting inside admin template modules.
*   **Your Task**: Render a simple visual badge for deprecated plugins.

### 📋 Requirements
- [ ] Renders a warning label `"DEPRECATED"` on extension detail lines if the plugin class metadata contains `is_deprecated = True`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/admin/extension_list.html` (Role: Extension configurations)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add label rendering code inside row headers**:
    ```html
    <div class="extension-info">
        {{ext.info.name}}
        {% if ext.is_deprecated %}
            <span class="label label-danger" style="background: red; color: white; padding: 2px 5px; font-size: 10px;">DEPRECATED</span>
        {% endif %}
    </div>
    ```

---

## Junior User Story: JUS-28 - Log Auth Failure Browser Agent

### 👤 Scenario & Onboarding Goal
*   **Context**: Security teams need to check if login failures are triggered by malicious automated scripts or normal browsers.
*   **What you will learn**: Extracting request user-agent headers in Python views.
*   **Your Task**: Log client user agent strings during failed authentications.

### 📋 Requirements
- [ ] Log failed authentication attempts along with the request's `HTTP_USER_AGENT` header string.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/views.py` (Role: Login route controller)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate failed login form validator block**:
    Find where the form fails authentication checks.
2.  **Add log triggers inside view handlers**:
    ```python
    import logging
    logger = logging.getLogger(__name__)

    # Inside login failure branch
    user_agent = request.META.get('HTTP_USER_AGENT', 'Unknown')
    logger.info(f"Failed login attempt. User agent: {user_agent}")
    ```

---

## Junior User Story: JUS-29 - PDF Export Footer

### 👤 Scenario & Onboarding Goal
*   **Context**: Printed or PDF-exported review request detail sheets need a timestamp signature.
*   **What you will learn**: Designing printable templates.
*   **Your Task**: Add a print-only footer containing generated timestamp information.

### 📋 Requirements
- [ ] Print sheets must display a standard signature line: `"Generated via Review Board PDF Export."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/reviews/review_request_box.html` (Role: PDF export layouts)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Insert print-only layout blocks inside layouts**:
    ```html
    <div class="print-only-footer" style="display: none; text-align: center; margin-top: 50px;">
        <p>Generated via Review Board PDF Export. Timestamp: {% now "Y-m-d H:i:s" %}</p>
    </div>
    ```
2.  **Toggle display classes inside print media sheets**:
    ```css
    @media print {
        .print-only-footer {
            display: block !important;
        }
    }
    ```

---

## Junior User Story: JUS-30 - Block Duplicate Groups

### 👤 Scenario & Onboarding Goal
*   **Context**: Authors accidentally add the same review group multiple times to a draft, causing query duplicates.
*   **What you will learn**: Custom set checking validations in Django array updates.
*   **Your Task**: Enforce unique arrays for review group assignments.

### 📋 Requirements
- [ ] Prevent assigning duplicate groups to review request draft mappings.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/reviews/models/review_request_draft.py` (Role: Model updates)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add validation checks in save hooks**:
    ```python
    def clean(self):
        super(ReviewRequestDraft, self).clean()
        groups = self.target_groups.all()
        # Enforce unique sets
        if len(groups) != len(set(groups)):
            raise ValidationError('Duplicate group assignments are not allowed.')
    ```
