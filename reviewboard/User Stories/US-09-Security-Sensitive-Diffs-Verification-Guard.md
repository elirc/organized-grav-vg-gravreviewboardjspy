# User Story: US-09 - Security-Sensitive Diffs Verification Guard

## 👤 Stakeholder / PM Perspective
*   **As a**: Chief Information Security Officer (CISO)
*   **I want to**: Automatically flag any comment issue opened on diff lines touching security-sensitive files (like `settings.py`, `.env`, `urls.py`, or SQL migration files) as `require_verification = True`.
*   **So that**: Developers cannot close review suggestions touching critical configurations without senior/peer verification.

## 📋 Acceptance Criteria
- [ ] Comment issues created on file paths ending with critical keywords (e.g. `.env`, `settings.py`, `migrations/`) must carry `require_verification = True` in their `extra_data` model dictionary.
- [ ] Authors of comments are blocked from verifying their own suggestions, requiring an independent admin or reviewer to close the issue.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Model Save Interceptor
*   **File**: `reviewboard/reviews/models/base_comment.py`
*   **Changes**: Insert a file-path verification check inside `BaseComment.save()` during the initial creation phase:
    1.  Locate `save()` on `BaseComment`. Ensure we can extract the related file path if this is a diff comment:
        ```python
        # Inside BaseComment.save()
        def save(self, *args, **kwargs):
            # 1. Detect if this is a new diff comment with an issue opened
            is_new = self.pk is None
            if is_new and not self.is_reply() and self.issue_opened:
                # 2. Extract the file path from the filediff association
                if hasattr(self, 'filediff') and self.filediff:
                    file_path = self.filediff.dest_file
                    
                    # 3. Check for security-sensitive target patterns
                    security_patterns = ('.env', 'settings.py', 'urls.py', 'migrations/')
                    if any(pattern in file_path for pattern in security_patterns):
                        # Force require_verification
                        self.require_verification = True
                        
            # Proceed with parent save transaction
            super().save(*args, **kwargs)
        ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_comment.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_comment.py
    ```
*   **Test Cases to Add**:
    1.  `test_comment_on_settings_py_forces_verification`: Simulates creating a diff comment targeting `/configs/settings.py` with `issue_opened = True`. Asserts that `comment.require_verification` is automatically set to `True` post-save.
    2.  `test_comment_on_readme_does_not_force_verification`: Same as above, targeting `/docs/README.md`. Asserts that `require_verification` evaluates to `False`.
