# Validation and known limitations

## Observed local tests (original exports)

- Lead Finder discovered businesses and wrote deduplicated rows.
- Contact Finder extracted public business emails and recorded unsuccessful attempts.
- Project Hunter generated structured analysis, scores and drafts for four leads and updated Sheets.
- Initial outreach delivered a test email and saved its Gmail message and thread IDs.
- Reply Tracking matched a simulated reply and cleared the pending follow-up date.
- Follow-up preparation verified a no-reply thread and stored a draft.
- Follow-up Sender delivered a test message in the original conversation and recorded the final status.
- Master ran all three child workflows without an execution error. The final output was an empty placeholder; no fresh end-to-end analyzed lead was demonstrated in that run.

## Known limitations

- Contact Finder may repeat unsuccessful checks and append repeated notes. Its website-not-found node writes a different note than the filter expects. Website matching and email extraction are heuristic; addresses are not deliverability-verified.
- The exported Serper HTTP nodes use parameter names `g1` and `h1` (digit one); inspect and change to `gl` and `hl` (lowercase L) if required by the API before deployment. Original logic is preserved in the portfolio copies.
- Follow-up Gmail Reply may copy the sending mailbox itself. A test reached the intended inbox, but initial outreach previously landed in spam. Authentication passing does not guarantee delivery.
- Reply Tracking currently matches only `Sent` leads and same-thread, same-sender replies. It does not cover all later statuses or separate threads, and automated replies may be misclassified.
- A send followed by a failed sheet update can cause duplicate initial outreach on retry. Concurrent runs and reply/send races are not fully handled.
- AI analysis is hypothetical and requires human verification. No paid customer acquisition or business outcome is claimed.
- Before production, restrict outbound web requests to public destinations (including redirects), review data handling, add reliable suppression and idempotency, and validate all error branches.

## Export changes

Removed credential bindings, private spreadsheet references, instance and workflow identifiers, webhook identifiers and pinned execution data. Replaced spreadsheet and child-workflow selectors with setup placeholders. All workflows remain inactive. Node logic, names, connections, campaign defaults and prompts were otherwise preserved. This is a sanitized template, not a drop-in replacement for the working local installation.
