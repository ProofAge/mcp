---
name: proofage-support
description: Look up ProofAge verifications and handle support requests through the ProofAge MCP server. Use when the user asks why a verification was declined, for approval figures, to send a verification link, to check or replay webhook deliveries, to correct a misread document field, to approve a declined verification or decline an approved one by hand, to finish a verification that waits for review, to block or unblock a face, or to erase a person's data.
---

# ProofAge support

Use the `proofage` MCP server. If it is not connected, tell the user to sign in: `/mcp` in Claude Code, MCP settings in Cursor.

## Which tool answers which request

| Request | Tool |
| --- | --- |
| Why was a verification declined? | `get-verification`. Read `decision.final_reason`, with `reason_label`, `severity` and `scope`. Do not read the reason from `result_summary`: it can be stale. |
| Approval rate or other dashboard figures | `get-verification-stats`. It gives the same numbers as the console's dashboard, for live workspaces. |
| Did someone verify more than once? Find verifications for a user | `list-verifications`, filtered by `external_id`. |
| Send a verification link | `create-verification` in the right workspace (see `list-workspaces`). It returns the URL to send. |
| A webhook did not arrive or the handler fails | `list-webhook-deliveries`. To send a failed delivery again, use `retry-webhook-delivery`; to send the latest delivery of a verification again whatever the answer was, use `resend-webhook-delivery`. In a test workspace, `get-webhook-delivery-request` returns the exact signed request to replay against a local handler. The last three need the Administrator or Developer role. |
| A webhook was answered with `403`, `406`, `429` or `503` and an HTML page | The site's firewall stopped it, usually a Cloudflare challenge (`Just a moment...`). Read `/integration/webhooks-blocked` with `read-docs-page`, tell the user the address to allow and the webhook path, and send the delivery again with `resend-webhook-delivery` once they have changed the firewall. |
| A document field was read wrongly | `correct-document-fields`. The status stays the same and no check is re-run, except the comparison with the expected details, if the verification has them. Administrator or Support specialist role. |
| Approve a declined verification, or decline an approved one, by hand | `prepare-approve-verification` / `confirm-approve-verification`, or `prepare-decline-verification` / `confirm-decline-verification`. Any workspace type and any decline reason. Approving sends the webhook the new status and does not change the document data; if a field was misread, correct it with `correct-document-fields` too. `get-verification` shows earlier decisions in `decision_history`. |
| Finish a live verification in `review` | It waits because the document did not match the expected name or date of birth, or could not be compared. Find what waits with `list-verifications` and `statuses: ["review"]`, and keep the rows whose `mode` is `live`: a test verification in `review` waits for `set-test-verification-outcome` instead. The list covers the last 7 days by creation date unless you pass `date_from` and `date_to`, at most 31 days apart, so look further back in steps for older ones. Read `expected_details` with `get-verification` and show the user the expected values beside the ones on the document. Then use the same approve or decline tools, with the user's own reason. If a field was misread, correct it first with `correct-document-fields`: the comparison runs again and the status stays `review`. Once the document data is erased or deleted, the verification can only be declined. |

## Deciding by hand, blocking, unblocking and erasing

Approving or declining by hand, blocking a face, unblocking a face and erasing a person's data take two steps each.

1. Call the `prepare-` tool. It changes nothing and returns a preview and a short-lived token.
2. Show the preview to the user and wait for their agreement.
3. Call the matching `confirm-` tool with the token, the exact confirmation phrase and a reason. The reason is the user's own words: ask them for it, never write one yourself.

Erasing personal data cannot be undone. Use it only for a real request to erase, never to tidy up.

## If a tool is missing

The server lists only the tools the user's role may use. If a tool you need is not listed, the user's role does not allow it. Say so and do not look for a way around it.
