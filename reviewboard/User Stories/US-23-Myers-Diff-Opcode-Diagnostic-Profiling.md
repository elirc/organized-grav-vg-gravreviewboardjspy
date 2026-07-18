# User Story: US-23 - Myers Diff Opcode Diagnostic Profiling

## 👤 Stakeholder / PM Perspective
*   **As an**: Infrastructure Engineer
*   **I want to**: Automatically track and log the execution time of our Myers diff parsing algorithm (`myersdiff.py`) whenever a new diff is uploaded or rendered.
*   **So that**: We can identify performance regressions, target optimization budgets, and isolate unusually slow patch files that delay our processing queue.

## 📋 Acceptance Criteria
- [ ] Measure Myers algorithm opcode calculation time in milliseconds.
- [ ] Log execution metrics (file path, file size, processing time in milliseconds) to standard diagnostic logs if execution exceeds 500ms.
- [ ] Ensure that profiling computations do not introduce operational performance overhead to diff parsing operations.

---

## 🛠️ Step-by-Step Technical Implementation Plan

### Step 1: Algorithmic Performance Profiling Tracing
*   **File**: `reviewboard/diffviewer/myersdiff.py`
*   **Changes**: Wrap Myers opcode generation cycles inside high-resolution timers:
    ```python
    import logging
    import time

    logger = logging.getLogger('reviewboard.diffviewer.performance')

    # Inside MyersDiff class (or wherever Myers calculation executes)
    def calculate_opcodes(self, *args, **kwargs):
        # 1. Capture high-resolution start time
        start_time = time.perf_counter()
        
        # 2. Run core Myers calculations
        opcodes = super().calculate_opcodes(*args, **kwargs)
        
        # 3. Calculate latency
        duration_ms = (time.perf_counter() - start_time) * 1000.0
        
        # 4. Log if execution exceeds threshold (e.g. 500ms)
        if duration_ms > 500.0:
            file_name = getattr(self, 'dest_file', 'unknown')
            file_size = len(getattr(self, 'new_data', ''))
            logger.warning(
                f"[MYERS-DIFF-PROFILE-SLOW] File: {file_name} | "
                f"Size: {file_size} bytes | Duration: {duration_ms:.2f}ms"
            )
            
        return opcodes
    ```

### Step 2: Verification & Test Rigs
*   **File**: `reviewboard/diffviewer/tests/test_myersdiff.py`
*   **Execution Command**:
    ```bash
    pytest reviewboard/diffviewer/tests/test_myersdiff.py
    ```
*   **Test Cases to Add**:
    1.  `test_myers_profiling_logs_on_slow_executions`:
        Mocks the performance logger (`reviewboard.diffviewer.performance.logger`) using `unittest.mock`.
        Injects a mock slow-running Myers calculation (or seeds large artificial patch files).
        Asserts that the warning log message contains `[MYERS-DIFF-PROFILE-SLOW]`.
