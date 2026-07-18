# User Story: US-11 - Comment Reopen Email Notifications

## 👤 Stakeholder / PM Perspective
*   **As a**: Reviewer
*   **I want to**: Receive an automated email notification whenever a developer reopens a comment issue that I previously marked as `RESOLVED` or `DROPPED`.
*   **So that**: I can immediately review the developer's rationale for reopening, prevent oversight on critical changes, and maintain high standards of code review loops.

## 📋 Acceptance Criteria
- [ ] Reopening a comment issue (changing `issue_status` back to `OPEN`) must emit the standard `comment_issue_status_updated` Django signal.
- [ ] A dedicated signal listener must capture this event and verify if the previous status was `RESOLVED` or `DROPPED`.
- [ ] If validated, the listener must construct and queue an HTML/plain text email notification sent to the original comment author's email address.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Signals Registration & Mapping
*   **File**: `reviewboard/notifications/email/hooks.py` or `reviewboard/notifications/email/views.py`
*   **Changes**: Bind a custom signal receiver to `comment_issue_status_updated` in the initialization code:
    ```python
    from reviewboard.reviews.signals import comment_issue_status_updated

    # Define custom receiver
    def on_comment_issue_status_reopened(sender, comment, prev_status, cur_status, **kwargs):
        from reviewboard.reviews.models.base_comment import BaseComment
        from reviewboard.notifications.email.backend import send_issue_reopened_email
        
        # 1. Enforce gate: only notify if the issue transitioned from closed/resolved to open
        if prev_status in (BaseComment.RESOLVED, BaseComment.DROPPED) and cur_status == BaseComment.OPEN:
            # 2. Get the comment author's email (who originally opened the issue)
            comment_author = comment.get_review().user
            
            # 3. Trigger email compilation
            send_issue_reopened_email(comment_author, comment)

    # Connect signal
    comment_issue_status_updated.connect(on_comment_issue_status_reopened)
    ```

### Step 2: Email Compilation & Dispatch
*   **File**: `reviewboard/notifications/email/backend.py`
*   **Changes**: Write the transactional email rendering and dispatch function:
    ```python
    from django.core.mail import EmailMultiAlternatives
    from django.template.loader import render_to_string

    def send_issue_reopened_email(recipient_user, comment):
        # 1. Load context details
        review_request = comment.get_review_request()
        context = {
            'recipient': recipient_user,
            'comment': comment,
            'review_request': review_request,
            'review_url': comment.get_review_url()
        }
        
        # 2. Render templates
        subject = f'[Review Board] Reopened Issue: Review Request #{review_request.id}'
        text_content = render_to_string('notifications/email_issue_reopened.txt', context)
        html_content = render_to_string('notifications/email_issue_reopened.html', context)
        
        # 3. Compile email and send
        msg = EmailMultiAlternatives(
            subject=subject,
            body=text_content,
            from_email='noreply@example.com',
            to=[recipient_user.email]
        )
        msg.attach_alternative(html_content, "text/html")
        msg.send(fail_silently=True)
    ```

### Step 3: Verification & Test Rigs
*   **File**: `reviewboard/notifications/tests/test_email.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/notifications/tests/test_email.py
    ```
*   **Test Cases to Add**:
    1.  `test_reopen_issue_sends_email`: Spawns a comment with status `RESOLVED`. Uses a mock mail outbox (`django.core.mail.outbox`). Transitions comment status to `OPEN` and saves. Asserts that the outbox contains exactly 1 email sent to the comment author with "Reopened Issue" in the subject line.
