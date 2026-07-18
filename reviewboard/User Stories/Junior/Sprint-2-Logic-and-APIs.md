# Sprint 2: Logic, Models, and APIs (JUS-11 to JUS-20)

Welcome to Sprint 2! This sprint guides you through the backend model layer, database signals, input sanitizations, and the REST API boundary.

---

## Junior User Story: JUS-11 - Email Footer Signature

### 👤 Scenario & Onboarding Goal
*   **Context**: We need to brand all automated notification emails with a standard signature footer so recipients know it comes from Review Board.
*   **What you will learn**: Modifying shared email templates.
*   **Your Task**: Add a standard signature to the notification email layouts.

### 📋 Requirements
- [ ] Append the footer text `"Sent automatically by Review Board."` to all email notification bodies.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/notifications/email_footer.txt` (Role: Base layout signature file)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open the Footer Template File**:
    Find `reviewboard/templates/notifications/email_footer.txt`.
2.  **Add signature footer**:
    ```text
    -- 
    Sent automatically by Review Board.
    For settings, visit http://{{domain}}/account/preferences/
    ```

---

## Junior User Story: JUS-12 - Username Lowercase Enforcement

### 👤 Scenario & Onboarding Goal
*   **Context**: Users registering accounts with uppercase letters (e.g. `DevUser`) sometimes fail authentication calls that expect case-insensitive usernames.
*   **What you will learn**: Overriding values inside Django forms before saving.
*   **Your Task**: Lowercase all newly registered usernames automatically.

### 📋 Requirements
- [ ] Newly registered usernames must automatically convert to lowercase strings before insertion.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/forms.py` (Role: Signup forms verification)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate signup validation field**:
    Find `RegistrationForm.clean_username` or equivalent method block in `reviewboard/accounts/forms.py`.
2.  **Apply lowercase mutations**:
    ```python
    def clean_username(self):
        username = self.cleaned_data.get('username', '')
        # Force all-lowercase representation
        return username.strip().lower()
    ```

---

## Junior User Story: JUS-13 - Clipboard Copy Dashboard Link

### 👤 Scenario & Onboarding Goal
*   **Context**: Developers frequently want to copy review links to share over chats, but manual copies are slow.
*   **What you will learn**: Simple HTML click actions and browser navigator interfaces in Backbone.
*   **Your Task**: Add a simple copy button to review headers.

### 📋 Requirements
- [ ] Render a link labeled `"Copy Link"` next to the request dashboard header.
- [ ] Clicking the link copies the current URL to the user's clipboard.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/reviews/review_request_box.html` (Role: Request detail templates)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Insert copy trigger link inside header**:
    ```html
    <a href="#" id="copy-review-url-btn" onclick="navigator.clipboard.writeText(window.location.href); alert('Link copied!'); return false;" style="margin-left: 10px; font-size: 11px;">Copy Link</a>
    ```

---

## Junior User Story: JUS-14 - Hide Closed Issues Toggle

### 👤 Scenario & Onboarding Goal
*   **Context**: Review request detail pages become cluttered with dozens of resolved, closed issues.
*   **What you will learn**: Dynamic DOM manipulation and item classes toggling in jQuery.
*   **Your Task**: Add a toggle switch to show or hide closed issues.

### 📋 Requirements
- [ ] Add a checkbox labeled `"Hide Closed Issues"` above the issues list grid.
- [ ] Toggling the checkbox hides all comment entries with the CSS class `.issue-resolved` or `.issue-dropped`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/reviews/views/reviewRequestEditorView.js` (Role: Manages request detail views)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add element mapping inside Backbone View**:
    Inside the view's render loop or template hook, insert a checkbox element:
    ```javascript
    const $toggle = $('<input type="checkbox" id="hide-closed-issues-chk"> <label>Hide Closed Issues</label>');
    ```
2.  **Bind click listener events**:
    ```javascript
    events: {
        'change #hide-closed-issues-chk': '_onToggleClosedIssues',
    },
    
    _onToggleClosedIssues: function(e) {
        const hide = $(e.target).is(':checked');
        $('.issue-resolved, .issue-dropped').toggle(!hide);
    }
    ```

---

## Junior User Story: JUS-15 - SCM Protocol Prefix Check

### 👤 Scenario & Onboarding Goal
*   **Context**: Administrators type invalid local file system paths instead of network protocols when configuring repositories.
*   **What you will learn**: Input format validations inside SCM models.
*   **Your Task**: Force repository paths to start with network-safe prefixes.

### 📋 Requirements
- [ ] Repository path strings must start with a valid protocol prefix (e.g. `http://`, `https://`, `git://`, `svn://`, `ssh://`, or `cvs://`).
- [ ] Reject other patterns with: `"Path must utilize a valid network SCM protocol prefix."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/scmtools/models.py` (Role: Repository model definitions)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open models definition**:
    Find `Repository` clean method.
2.  **Add path validation checks**:
    ```python
    def clean(self):
        super(Repository, self).clean()
        path = self.path or ''
        allowed_prefixes = ('http://', 'https://', 'git://', 'svn://', 'ssh://', 'cvs://', 'git@')
        if path and not any(path.startswith(prefix) for prefix in allowed_prefixes):
            raise ValidationError({
                'path': 'Path must utilize a valid network SCM protocol prefix.'
            })
    ```

---

## Junior User Story: JUS-16 - Email Format Model Validation

### 👤 Scenario & Onboarding Goal
*   **Context**: We need to block accounts created with broken emails directly at the database schema layer before they save.
*   **What you will learn**: Django email validation helpers inside models.
*   **Your Task**: Add strict email format checks to profiles.

### 📋 Requirements
- [ ] Enforce valid email syntax validation boundaries inside the profile creation process.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/models.py` (Role: User Profiles)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open Profiles or signup forms module**:
    Verify how the user profiles are constructed.
2.  **Configure Validator imports**:
    ```python
    from django.core.validators import validate_email
    from django.core.exceptions import ValidationError

    def clean_email(email_str):
        try:
            validate_email(email_str)
        except ValidationError:
            raise ValidationError('Invalid email address formatting structure.')
    ```

---

## Junior User Story: JUS-17 - Diff Trailing Spaces Highlight

### 👤 Scenario & Onboarding Goal
*   **Context**: Trailing spaces inside source code files cause visual drift. Developers want them clearly highlighted.
*   **What you will learn**: Dynamic CSS class generation in diff rendering engines.
*   **Your Task**: Highlight trailing spaces inside rendered diff viewer lines.

### 📋 Requirements
- [ ] Any line in a diff viewer that contains trailing spaces must carry the CSS style indicator class `.has-trailing-spaces`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/diffviewer/chunk_generator.py` (Role: Breaks patches into rendered code chunks)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Find the line generator mapping loop**:
    Look for where diff line classes are appended in `chunk_generator.py`.
2.  **Add whitespace class flag**:
    ```python
    # Inside line parsing loops
    if line_content.endswith(' '):
        line_classes.append('has-trailing-spaces')
    ```
3.  **Define CSS styles**: Add custom styling in `index.css`:
    ```css
    .has-trailing-spaces {
        background-color: rgba(255, 0, 0, 0.15) !important;
    }
    ```

---

## Junior User Story: JUS-18 - Diff Line Length Warning

### 👤 Scenario & Onboarding Goal
*   **Context**: Many organizations enforce an 80-character line limit. We want to flag long lines.
*   **What you will learn**: Python string length operations inside chunk processing.
*   **Your Task**: Add warning classes to code lines exceeding 80 characters.

### 📋 Requirements
- [ ] Any line in a rendered diff with a length greater than 80 characters must carry the class `.line-too-long`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/diffviewer/chunk_generator.py` (Role: Diff line parser)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate line generation sequence**:
    Find where the line content is mapped inside the generator class.
2.  **Add length class checks**:
    ```python
    if len(line_content) > 80:
        line_classes.append('line-too-long')
    ```
3.  **Define warning styles**:
    ```css
    .line-too-long {
        border-right: 3px dashed rgba(255, 165, 0, 0.4);
    }
    ```

---

## Junior User Story: JUS-19 - Local Time Dashboard Timestamps

### 👤 Scenario & Onboarding Goal
*   **Context**: Dashboards currently list timestamps in UTC, forcing developers to manually calculate relative local times.
*   **What you will learn**: JavaScript standard date manipulation.
*   **Your Task**: Format dashboard dates into local user timezones.

### 📋 Requirements
- [ ] Dashboard timestamps must show times converted to the local client browser timezone.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/dashboard/views/dashboardView.js` (Role: Formats list rows)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate the row rendering handler**:
    Find where time elements are compiled in `dashboardView.js`.
2.  **Replace UTC string parser inside templates**:
    ```javascript
    // Convert UTC timestamp to local browser presentation format
    const utcDate = new Date($(el).data('timestamp'));
    $(el).text(utcDate.toLocaleString());
    ```

---

## Junior User Story: JUS-20 - Review Groups Alphabetical Sorting

### 👤 Scenario & Onboarding Goal
*   **Context**: When choosing groups, lists appear in insertion order, making it hard to find groups.
*   **What you will learn**: Ordering meta configurations in Django database models.
*   **Your Task**: Enforce default alphabetical ordering on all review groups.

### 📋 Requirements
- [ ] Review group list queries must return groups sorted alphabetically by name by default.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/reviews/models/group.py` (Role: Group models)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open Review Group definition**:
    Find class `Group`.
2.  **Set model Meta parameters**:
    ```python
    class Group(models.Model):
        # ... fields
        
        class Meta:
            ordering = ['name']
    ```
