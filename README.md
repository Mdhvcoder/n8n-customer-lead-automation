# Customer Inquiry Automation | n8n

A self-hosted lead intake and email reconciliation prototype for small service businesses. It reduces manual data entry, acknowledges inquiries and helps operators investigate incomplete notifications.

## Architecture

```mermaid
flowchart TD
 A[Quote request form] --> B[Generate inquiry ID]
 B --> C[Look up ID in Google Sheets]
 C --> D{ID exists?}
 D -->|Yes| E[Stop]
 D -->|No| F[Append inquiry with Pending statuses]
 F --> G[Customer confirmation]
 F --> H[Owner notification]
 G --> I[Update customer status]
 H --> J[Update owner status]
 K[Automatic workflow failure] --> L[Global error handler]
 L --> M[Gmail alert]
 N[Manual recovery by inquiry ID] --> O[Check statuses and search sent mail]
 O --> P{Exact subject, recipient and SENT label match?}
 P -->|Yes| Q[Reconcile status and Gmail timestamp]
 P -->|No| R[Manual review output]
```

## Workflows

| File | Purpose |
|---|---|
| `workflows/customer-inquiry-automation.json` | Nine-node form intake, lead storage and notifications |
| `workflows/customer-inquiry-recovery.json` | Twenty-node manual recovery; skips completed statuses and verifies sent messages before updating rows |
| `workflows/global-error-handler.json` | Two-node error trigger and email alert |

## Installation

1. Use a self-hosted n8n instance (developed with n8n 3.7.4), Google Sheets and Gmail OAuth credentials. Use a test mailbox and sheet first.
2. Create a spreadsheet with a tab named `Inquiries_v2`. Paste the following tab-separated header row into A1:

```tsv
Inquiry Id	Customer name	Email address	Service Required	Budget(CAD)	Message	Customer Email Status	Owner Email Status	Customer Email Sent At	Owner Email Sent At
```

3. Import each JSON through the n8n workflow editor. All templates are inactive. Select your own credentials in every Gmail and Google Sheets node. Replace `YOUR_SPREADSHEET_ID` in every Sheets node and select the tab; verify manual column mappings after selection.
4. Replace `owner@example.com` in the primary owner notification, recovery owner search, recovery owner validation and global error alert. Use the same owner address for the first three; keep the validation address lowercase. Use the same sending mailbox for primary and recovery workflows. Adjust `America/Regina` if needed.
5. Save the error handler, then select it in the primary workflow's Settings > Error workflow. The original instance-specific link was removed. Test automatic error handling with a separate scheduled failure workflow; manual executions do not trigger the error workflow in the same way.
6. Test the primary form using its test URL. Verify one new row, both emails, and both status updates. Publish only after testing and securing the endpoint. Do not expose the editor publicly.
7. To reconcile a record, set `YOUR_INQUIRY_ID` in Recovery Input to an existing ID and manually execute the recovery workflow. Inspect any Manual Review Required outputs; no emails are resent automatically.

## Development and validation

The original configured workflows were tested by the project author with fresh form submissions, Gmail notifications, status tracking, simulated partial failures, missing and invalid inquiries, repeated recovery, forced owner verification failure and a customer timestamp regression test. The latter verified that the owner timestamp remained unchanged. The public templates have been statically checked for JSON validity and preserved connections, but have not been imported or executed after sanitization.

## Limitations and operational safeguards

- Inquiry IDs use the n8n execution ID; separate submissions or replays can generate new IDs. This is not full submission deduplication or exactly-once processing. Use a durable idempotency key and atomic unique constraint for production.
- Sheets lookups may return only the first matching row; configure return-all-matches where supported and enforce unique IDs before recovery. Concurrent operations are not protected by locks or transactions.
- Gmail searches examine one candidate; a mismatch or absent result requires manual review. Older emails without inquiry IDs may not match. Manual review outputs are visible in n8n, not persisted or sent as alerts.
- Sent indicates a successful send operation or verified sent-mail evidence, not recipient delivery. Primary timestamps record status update time; recovery timestamps use Gmail internalDate. A failure can prevent downstream branches from running.
- The error handler uses Gmail too, so a Gmail outage or credential failure may prevent alerts. Use an independent monitoring channel for production.
- Public forms require abuse prevention, access controls where appropriate, privacy safeguards, execution-data retention policies and durable HTTPS hosting. Review spreadsheet formula injection risks and validate untrusted inputs before production use.
- This is a portfolio prototype, not a production SLA or security certification. No additional software spending was required for the local development setup; hosting and service costs may apply.

## Public template privacy

Private spreadsheet identifiers and cached URLs, credential references, owner email, recovery test ID, workflow/instance metadata and original webhook identifiers were removed or replaced. Webhook identifiers were regenerated. Node IDs and workflow logic were retained. Configure your own resources before use. Never commit credential exports, customer records, database backups or unredacted screenshots.
