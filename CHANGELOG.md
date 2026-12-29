# Changelog

## 1.4.3

- Tool reference: `resend-webhook-delivery` sends to the workspace's current webhook URL, not to the address of the original delivery. When the workspace has no webhook URL, it answers `NO_WEBHOOK_URL`. A subscription's delivery still goes to the subscription's URL.

## 1.4.2

- Tool reference: the approve and decline tools also finish a live verification in `review`, where it waits when the ID document does not match the expected name or date of birth, or could not be compared with them. `set-test-verification-outcome` can rehearse that in a test workspace.
- The support skill explains how to finish a verification that waits for review.

## 1.4.1

- Tool reference: `create-workspace` and `update-workspace` take a minimum age (`age_threshold`) from 16 to 21 for facial age estimation; it used to be exactly 18. Document verification still takes 16 to 25.

## 1.4.0

- New tool: `whoami` says who the assistant is connected as: your name, email, role and company. It takes no input and every role has it.

## 1.3.0

- New tools: `prepare-approve-verification` / `confirm-approve-verification` approve a declined verification by hand, in any workspace type and for any decline reason; `prepare-decline-verification` / `confirm-decline-verification` decline an approved one. Both need a reason in the person's own words and are open to the Administrator, Developer and Support specialist roles. `get-verification` returns every earlier decision by hand in `decision_history`.
- The support skill names the new tools and asks the agent to take the reason from the user.

## 1.2.3

- Google Antigravity can connect: its app, CLI and IDE, and its Remote Agents, are among the clients the server lets register.
- Tool reference: `create-workspace` says Amazon Rekognition Face Liveness (`liveness_check: aws`) is chosen with `update-workspace`, which now offers it to every account on live workspaces with a card or invoice billing.

## 1.2.2

- Tool reference: `create-workspace` and `update-workspace` take `mobile_only` ("Mobile devices only": a person on a computer is sent to a phone); `set-test-verification-outcome` also finishes a verification nobody opened and takes the document data to report; `list-webhook-deliveries` says why a delivery failed (`failure_cause`, `failure_detail`).

## 1.2.1

- The integration skill names the Go SDK (`github.com/ProofAge/go-sdk`) and the Ruby SDK (the `proofage` gem) among the official server SDKs, as the published integration prompt does.

## 1.2.0

- Webhooks blocked by the site's firewall. The integration prompt now checks that the test webhook, and later the first live one, reached the handler. If a Cloudflare challenge or another firewall answered instead, the agent reads the new docs page and tells the user what to allow. Both skills and the rule describe the signs (a `403`, `429` or `503` with an HTML page) and the fix; the support skill adds `resend-webhook-delivery`.

## 1.1.1

- Listed in the Cursor directory; README links every listing and `RELEASING.md` says how to update them.
- Clearer description and keywords; the rule says when it applies.
- Support skill: webhook retries, test-only request replay, and correcting document fields.

## 1.1.0

- First release of this repository: plugin for Cursor and Claude Code, two skills, a Cursor rule, the generated tool reference, and the MCP Registry entry.
