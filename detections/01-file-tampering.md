# File Tampering (T1565.001)
**Goal:** Detect changes to a monitored file.
**Steps:** Created, edited and deleted a file in `fim-test`.
**Expected rules:** 554 (added), 550 (modified), 553 (deleted). With the custom rule, edits show as 100100.
**Actual result:** [What fired]
**Evidence:** ![alert](../screenshots/01-fim-alert.png)
