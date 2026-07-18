# User Story: US-19 - Auto-Archive Inactive Drafts

## 👤 Stakeholder / PM Perspective
*   **As an**: Administrator
*   **I want to**: Run an automated daily job that automatically archives (deletes) any mutable review request drafts that have remained un-updated and inactive for more than 6 months.
*   **So that**: We free up unused database capacity, clear workspace debris, and ensure developers are only presented with active work-in-progress drafts.

## 📋 Acceptance Criteria
- [ ] Implement a custom `django-admin` command: `python manage.py archive_stale_drafts --days=180`.
- [ ] Running the command must query and safely delete all `ReviewRequestDraft` objects where `last_updated` is older than the threshold, without discarding the published base request.
- [ ] The command must log out the total number of deleted drafts and write audit records.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Create Django Management Command Structure
*   **File**: `reviewboard/reviews/management/commands/archive_stale_drafts.py`
*   **Changes**: Implement Django's `BaseCommand` handler architecture:
    ```python
    from datetime import timedelta
    from django.core.management.base import BaseCommand
    from django.utils import timezone
    from reviewboard.reviews.models.review_request_draft import ReviewRequestDraft

    class Command(BaseCommand):
        help = 'Archive and delete draft review requests inactive for N days.'

        def add_arguments(self, parser):
            parser.add_argument(
                '--days',
                type=int,
                default=180,
                help='Threshold in days to flag drafts as stale.'
            )

        def handle(self, *args, **options):
            days = options['days']
            cutoff = timezone.now() - timedelta(days=days)
            
            # Query target drafts
            stale_drafts = ReviewRequestDraft.objects.filter(last_updated__lt=cutoff)
            count = stale_drafts.count()
            
            if count == 0:
                self.stdout.write(self.style.SUCCESS('No stale drafts found to archive.'))
                return
                
            # Perform clean deletion
            stale_drafts.delete()
            
            self.stdout.write(self.style.SUCCESS(
                f'Successfully archived and deleted {count} stale drafts inactive since {cutoff.date()}.'
            ))
    ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/reviews/tests/test_commands.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/reviews/tests/test_commands.py
    ```
*   **Test Cases to Add**:
    1.  `test_archive_stale_drafts_command`:
        Creates a mock draft. Artificially updates `last_updated` to 7 months ago. Runs the management utility programmatically:
        ```python
        from django.core.management import call_command
        # Invoke command
        call_command('archive_stale_drafts', days=180)
        # Assert database record was successfully cleared
        ```
