# Setup and configuration

1. Run a compatible n8n instance (the exports use current node versions from the original installation; exact n8n release was not recorded).
2. Create a Google spreadsheet with a tab named `Leads`. Import the header-only CSV in this folder. Keep header spelling and case unchanged. Format Phone and Lead_ID as plain text.
3. Import the seven component JSON files first, then the master JSON. Keep workflows inactive during configuration.
4. Create credentials in n8n: Header Auth (`X-API-KEY` with your Serper key), Google Sheets OAuth2, Gmail OAuth2, and Google Gemini API. Enable the appropriate Google APIs and configure the OAuth redirect URL shown by your own n8n instance.
5. In every Google Sheets node, select your own spreadsheet and `Leads` tab. Replace `REPLACE_WITH_SPREADSHEET_ID`; refresh mappings if needed. Reconnect the appropriate credentials in every node requiring them. Select an available Gemini model if the exported model is unavailable.
6. In the master, reselect the imported Lead Finder, Contact Finder and Project Hunter workflows in their respective Execute Sub-workflow nodes. Keep Wait for Sub-Workflow Completion enabled. Confirm each child accepts input from another workflow.
7. Review the campaign configuration (industry, location, limit). The default is Real Estate, Hyderabad, India, 3. The limit caps the results retained by Lead Finder, not total API usage. Contact Finder and Project Hunter work across eligible rows in the shared sheet.
8. Before running, see the known export issues in validation.md, including Serper parameter spelling. Run the master manually with a small test campaign; verify actual sheet rows rather than relying only on green nodes.
9. To test email delivery, create a synthetic row addressed to a consenting test mailbox. Fill Email_Subject and Email_Draft; set Status to Approved only after review. Run Email Outreach manually and verify the Gmail message and sheet status. Reply in the same thread to test Reply Tracking. For follow-up testing use a separate sent test lead with no reply and an overdue date; review the draft and set Follow-up Approved only when ready. Never rerun a send blindly after a sheet update failure.

## Status lifecycle

`New` → `Ready for Review` → (manual) `Approved` → `Sent` → `Replied` or `Follow-up Ready` → (manual) `Follow-up Approved` → `Follow-up Sent`.

Gmail message and thread IDs are stored in Notes. Follow-up drafting replaces the original subject and draft in the sheet; the original message remains in Gmail. Keep reply tracking and sends supervised.
