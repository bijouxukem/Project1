# Postmortem: silent tool-resolution failure

## Summary

The agent appeared to run but its tools silently failed for roughly ten
hours. Tasks were accepted, yet the underlying tool primitives never
executed — the worst failure mode, because nothing looked broken.

## Root cause

A configuration change (`disabled_toolsets`) stripped the primitive tools
the agent depended on. With the primitives gone, higher-level actions
resolved to nothing instead of erroring, so the system failed quietly
rather than loudly.

## Detection

End-to-end verification against disk: expected output files from the
intake-to-vault loop were not appearing, even though the agent reported
activity. Checking artifacts, not agent self-reports, exposed the gap.

## Fix

1. Restored the disabled toolsets in configuration (backup taken first).
2. Re-ran the intake-to-vault loop and confirmed files landed on disk.
3. Rebooted the host and confirmed services came back boot-enabled and
   the loop still worked — proving the fix survived restart, not just
   the current session.

## Lessons

- **Verify on disk.** An agent (or any system) reporting success is not
  evidence; the artifact is.
- **Silent failure is the enemy.** Prefer configurations that error
  loudly over ones that degrade quietly.
- **Reboot-test fixes.** A fix that does not survive restart is a
  workaround, not a fix.
- **Back up config before edits** so rollback is one step, not archaeology.
