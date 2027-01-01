# Web and native interfaces

Start with the familiar platform interaction. Use hierarchy, spacing and labels
to make the next action apparent. Give controls accessible names and visible
focus. Check keyboard, pointer, touch without hover and assistive navigation
where supported. Allow for larger text, narrow space and reduced motion.

Design populated, empty, pending, partial, offline, denied and failed states.
Acknowledge the first input immediately. Keep useful controls available while
optional data arrives. Reserve space for late content. Avoid flashes, moving
targets and repeated announcements. Offer a clear next step when progress stops.

Preserve focus, selection, scroll position and unsaved edits on safe returns.
Respect newer input over restoration. On an identity change or loss of access,
remove unsafe content and reject late responses from the old context.

Exercise a populated journey on the affected client. Start with the real entry
control, prove the first action succeeds without retry, then leave and return.
Delay independent responses, reverse their order and interrupt the task.
Observe intermediate states as well as the final screen. Distinguish feedback
from the point at which the user can actually continue.

For moving targets, record where the intended control appears before refresh.
Deliver one input at that original point as late data arrives. Assert the
intended destination opens once. A test that waits for stability or relocates
the control for the user can hide the failure.
