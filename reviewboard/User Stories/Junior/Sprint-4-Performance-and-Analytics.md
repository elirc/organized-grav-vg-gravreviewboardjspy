# Sprint 4: Performance, Analytics, and Infrastructure (JUS-31 to JUS-42)

Welcome to Sprint 4! These final onboarding tasks will guide you through client-side indicators, markdown styling, date helpers, database logs, SCM fallback notifications, and lightweight logins analytics.

---

## Junior User Story: JUS-31 - Backbone Comment Char Counters

### 👤 Scenario & Onboarding Goal
*   **Context**: We need to keep inline comments concise. Showing a real-time character counter encourages developers to be brief.
*   **What you will learn**: Binding key events in Backbone views and dynamic element updates.
*   **Your Task**: Add a character counter to inline comment forms.

### 📋 Requirements
- [ ] Render a counter `"0 / 500 characters"` below the comment textarea.
- [ ] The counter must update in real-time as the user types.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/reviews/views/commentDialogView.js` (Role: Inline comment popup)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add counter container**:
    ```javascript
    const $counter = $('<div class="char-counter" style="font-size: 10px; color: #888; margin-top: 4px;">0 / 500 characters</div>');
    ```
2.  **Bind keyboard dynamic change events**:
    ```javascript
    events: {
        'keyup .comment-text-input': '_onKeyTyped',
    },
    
    _onKeyTyped: function(e) {
        const text = $(e.target).val();
        $counter.text(text.length + " / 500 characters");
        if (text.length > 500) {
            $counter.css('color', 'red');
        } else {
            $counter.css('color', '#888');
        }
    }
    ```

---

## Junior User Story: JUS-32 - Clear Filters Reset Button

### 👤 Scenario & Onboarding Goal
*   **Context**: Users get lost setting multiple query filters on their search dashboards, needing a quick reset button.
*   **What you will learn**: Binding click events to clear URL query parameters.
*   **Your Task**: Add a button to clear all active dashboard filters.

### 📋 Requirements
- [ ] Render a button labeled `"Reset Filters"` on the search bar dashboard.
- [ ] Clicking the button must clear all query parameters from the window location.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/dashboard/dashboard.html` (Role: Dashboard search filters panel)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Insert the reset button in HTML**:
    ```html
    <button type="button" id="reset-filters-btn" onclick="window.location.search = '';" class="btn btn-secondary">Reset Filters</button>
    ```

---

## Junior User Story: JUS-33 - Markdown Syntax Highlight

### 👤 Scenario & Onboarding Goal
*   **Context**: Users forget if markdown is active in input fields. Providing a border styling helps guide them.
*   **What you will learn**: Toggling CSS styles on element focus events.
*   **Your Task**: Dynamically highlight active markdown edit boxes.

### 📋 Requirements
- [ ] Focus actions inside comment textareas must toggle active border styles.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/reviews/views/commentDialogView.js` (Role: Comment view focus handlers)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Triage focus selectors**:
    Add focus and blur listeners to the textarea elements.
    ```javascript
    events: {
        'focus .comment-text-input': '_onFocusInput',
        'blur .comment-text-input': '_onBlurInput',
    },
    
    _onFocusInput: function(e) {
        $(e.target).addClass('markdown-active-focus');
    },
    _onBlurInput: function(e) {
        $(e.target).removeClass('markdown-active-focus');
    }
    ```
2.  **Add styles to `index.css`**:
    ```css
    .markdown-active-focus {
        border-color: #0080ff !important;
        box-shadow: 0 0 5px rgba(0, 128, 255, 0.4);
    }
    ```

---

## Junior User Story: JUS-34 - Filter System Bots

### 👤 Scenario & Onboarding Goal
*   **Context**: General user lists get cluttered with automated system/bot accounts, confusing administrators.
*   **What you will learn**: Query filtering in Django databases.
*   **Your Task**: Exclude bot accounts from user listings.

### 📋 Requirements
- [ ] Standard user list API endpoint queries must exclude users flagged as `is_bot = True`.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/webapi/resources/user.py` (Role: Exposes user lists)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Open Query resolution method**:
    Find `get_queryset` in `UserResource`.
2.  **Add bot exclusion filter parameters**:
    ```python
    def get_queryset(self, request, *args, **kwargs):
        queryset = super(UserResource, self).get_queryset(request, *args, **kwargs)
        # Exclude bot accounts
        return queryset.filter(is_bot=False)
    ```

---

## Junior User Story: JUS-35 - Relative Timestamp Tooltip

### 👤 Scenario & Onboarding Goal
*   **Context**: Dashboard time rows show relative formats like `"3 hours ago"`. Reviewers need to see the exact time on hover.
*   **What you will learn**: standard HTML tooltip attributes.
*   **Your Task**: Add accurate tooltip titles to dynamic date fields.

### 📋 Requirements
- [ ] Rendered time spans must display the exact datetime ISO string as a tooltip.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/dashboard/dashboard_row.html` (Role: Format list times)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Insert tooltip title bindings**:
    ```html
    <time class="relative-time" title="{{row.last_updated|date:'Y-m-d H:i:s'}}" datetime="{{row.last_updated|date:'c'}}">
        {{row.last_updated|timesince}} ago
    </time>
    ```

---

## Junior User Story: JUS-36 - API Loading Spinner

### 👤 Scenario & Onboarding Goal
*   **Context**: Users click "Save" on comment boxes and think the application crashed because there is no visual indicator during API saves.
*   **What you will learn**: Controlling CSS visibility indicators during sync callbacks.
*   **Your Task**: Show a loading indicator during API transaction requests.

### 📋 Requirements
- [ ] Clicking the submit button triggers a spinner and disables double-clicks.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/static/rb/js/reviews/views/commentDialogView.js` (Role: Submit button actions)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Locate the submit button handler**:
    Find `_onSaveClicked` method.
2.  **Add spinner visibility toggle**:
    ```javascript
    _onSaveClicked: function() {
        const $btn = this.$('.btn-save');
        // Disable button to prevent double submit
        $btn.prop('disabled', true);
        // Show spinner element
        this.$('.spinner-icon').show();
        
        this.model.save({
            success: () => {
                this.$('.spinner-icon').hide();
            }
        });
    }
    ```

---

## Junior User Story: JUS-37 - Group Comments By File

### 👤 Scenario & Onboarding Goal
*   **Context**: Summary views display comments in insertion order, making it hard to follow reviews touching multiple files.
*   **What you will learn**: Django template grouping tags.
*   **Your Task**: Group review comment summaries by target file paths.

### 📋 Requirements
- [ ] Group comment lists by their corresponding target file path inside review request summary templates.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/reviews/review_request_box.html` (Role: Comment layout rendering)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Use Django template `regroup` tag**:
    ```html
    {% regroup comments by filediff.dest_file as comment_groups %}
    {% for group in comment_groups %}
        <h3>File: {{ group.grouper }}</h3>
        <ul>
            {% for comment in group.list %}
                <li>Line {{comment.first_line}}: {{comment.text}}</li>
            {% endfor %}
        </ul>
    {% endfor %}
    ```

---

## Junior User Story: JUS-38 - Guest Read-Only Fields

### 👤 Scenario & Onboarding Goal
*   **Context**: Guest accounts attempt to modify review settings, running into server error crashes.
*   **What you will learn**: Template conditional role checks.
*   **Your Task**: Disable setting forms for guest users.

### 📋 Requirements
- [ ] Disable all inputs inside settings forms if the active session user is a guest.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/templates/accounts/preferences.html` (Role: User settings template)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add disable check selectors inside inputs**:
    ```html
    <input type="text" name="display_name" value="{{profile.display_name}}" {% if user.is_guest %}disabled{% endif %}>
    ```

---

## Junior User Story: JUS-39 - Block Empty Reviews

### 👤 Scenario & Onboarding Goal
*   **Context**: Users submit blank reviews by mistake, clogging history tables with empty comments.
*   **What you will learn**: Basic model validations inside Django `clean()` hooks.
*   **Your Task**: Prevent saving reviews that contain no comments or text.

### 📋 Requirements
- [ ] Reviews must contain at least one comment or an overall review text body.
- [ ] Output: `"Reviews cannot be submitted blank."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/reviews/models/review.py` (Role: Core review models)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Implement clean validations**:
    ```python
    def clean(self):
        super(Review, self).clean()
        if not self.body_top and not self.comments.exists():
            raise ValidationError('Reviews cannot be submitted blank.')
    ```

---

## Junior User Story: JUS-40 - Auth DB Query Time Log

### 👤 Scenario & Onboarding Goal
*   **Context**: Authentication requests are sometimes slow. We need simple metric logs to isolate backend delays.
*   **What you will learn**: Wrapping functions with simple Python timing checks.
*   **Your Task**: Log execution latency on user logins.

### 📋 Requirements
- [ ] Log authentication latency in milliseconds.

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/views.py` (Role: Login controller)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add stopwatch counters inside login routing views**:
    ```python
    import time
    import logging
    logger = logging.getLogger(__name__)

    # Inside login post handler
    start = time.perf_counter()
    user = authenticate(username=username, password=password)
    latency_ms = (time.perf_counter() - start) * 1000.0
    logger.info(f"Auth check completed in {latency_ms:.2f}ms")
    ```

---

## Junior User Story: JUS-41 - SCM Host Down Fallback

### 👤 Scenario & Onboarding Goal
*   **Context**: When external SCM hosts like GitHub are down, users see blank error screens instead of elegant notices.
*   **What you will learn**: Exception handling and custom user error banners.
*   **Your Task**: Render a clean fallback notice when SCM tools fail.

### 📋 Requirements
- [ ] Catch SCM connections failures and render: `"Repository host is currently offline."`

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/diffviewer/views.py` (Role: Render diff viewer views)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Wrap diff load calls inside try-except hooks**:
    ```python
    # Inside view handler
    try:
        diff_data = repository.get_scmtool().get_file(...)
    except Exception as e:
        context['error_message'] = 'Repository host is currently offline. Please try again later.'
        return render(request, 'diffviewer/error.html', context)
    ```

---

## Junior User Story: JUS-42 - Track Login Success Ratios

### 👤 Scenario & Onboarding Goal
*   **Context**: We need to track general login success vs failure aggregates to monitor platform usage trends.
*   **What you will learn**: Python logging metrics triggers.
*   **Your Task**: Log structured records for successful and failed logins.

### 📋 Requirements
- [ ] Write a structured log entry on login success (`[LOGIN-SUCCESS]`) and login failures (`[LOGIN-FAILURE]`).

### 🗺️ Code Map & Files Involved
- [ ] `reviewboard/accounts/views.py` (Role: Login routing view)

### 🛠️ Step-by-Step Junior Implementation Guide
1.  **Add logging logs inside authentication branches**:
    ```python
    # Inside login view after authenticate()
    if user is not None:
        logger.info(f"[LOGIN-SUCCESS] User: {username}")
    else:
        logger.warning(f"[LOGIN-FAILURE] User: {username}")
    ```
