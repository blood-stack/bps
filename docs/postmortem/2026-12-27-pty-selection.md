# Terminal action selection

Extending the isolated PTY test with confirmed termination exposed a selection mismatch after switching views. The test waited for the expanded group to be selected and timed out. Lookup for bps PTY selection group after view switch returned unrelated browser and audio guidance. Check group selection and require exact owned PIDs before confirmation.

The test assumed selection would return to the first row after switching views and when an individual PID exited. Both transitions can retain the selected index. Explicit Home selects the group before confirming. The PTY test passed with the two disposable PIDs verified independently.
