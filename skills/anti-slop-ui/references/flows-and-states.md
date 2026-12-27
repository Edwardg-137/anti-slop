# Flows and states

Walk from the task's entry point through the first meaningful action to a verifiable outcome. Name the object being changed, where its value comes from, and where success should appear. Distinguish first use, empty results, a slow request and a failed request where those states can occur.

For a write, check invalid input, duplicate submission, a rejected save and a successful retry. Preserve the draft and the last confirmed value on failure. An optimistic update needs a recovery path. Keep errors attached to the right object if the user changes selection during a request.

After cancel or success, reopen the record and a different one. Verify that values, errors, focus and selection reflect the new context. Check that cancel leaves the committed value intact and that retry applies the intended change once.
