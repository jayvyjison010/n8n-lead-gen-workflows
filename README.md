# n8n Lead Gen Workflows

Import-ready n8n workflows for finding, enriching, and qualifying business leads, with opt-out-friendly outreach drafts.

## Workflows
| Workflow | What it does | Status |
|----------|--------------|--------|
| lead-finder | Pulls businesses from Google Places, dedupes, enriches, scores with Claude, saves to Google Sheets | In progress |

## How to use
1. In n8n, go to Workflows → Import from File.
2. Select the `workflow.json` from the workflow's folder.
3. Add your own credentials (Google Places, Google Sheets, Claude/Anthropic API, etc.).
4. Run with the Manual Trigger first to test.

## Responsible use
- Only collect publicly available business contact information.
- Include an opt-out in every message.
- Follow CAN-SPAM, GDPR, and the Philippines Data Privacy Act.
- Review drafts before sending.

## License
MIT
