# Facebook Comment-to-DM Automation (n8n + AI)

An n8n workflow that monitors comments on a Facebook Page's posts, uses an AI
agent to classify buying intent, and sends a personalized private DM + public
reply when intent is genuine — while silently ignoring irrelevant, spam, or
negative comments.

See `docs/architecture.md` for the full system diagram and design notes.

## Prerequisites

Before building this workflow, set up the following:

1. **n8n instance** (n8n Cloud or self-hosted)
2. **Meta Developer account** — a Facebook App with the **Webhooks** product added, and admin access to the target Facebook Page
3. **Google account** — for Google Sheets (campaign config)
4. **OpenAI-compatible API key** — for the AI Agent's LLM (e.g. OpenAI GPT-4o-mini / GPT-5-mini)

## Step 1 — Create the Google Sheet

Create a new Google Sheet named `Campaigns` with one tab:

**Tab: `Campaigns`**

| Campaign Name | Post ID | Trigger Keyword | Resource Link |
|---|---|---|---|
| Mini Drone Camera Offer | `1154823797724077_122101345239417483` | price, দাম, link, order, কিনতে চাই, কত টাকা, buy | https://wa.me/8801XXXXXXXXX?text=Drone%20Order |

- `Post ID` — must be captured from the **live webhook payload** (`body.entry[0].changes[0].value.post_id`) after the post goes live, not guessed from the Facebook UI URL — the two do not always match.
- `Trigger Keyword` — a comma-separated list of words/phrases the AI Agent uses as a reference signal; the agent also catches semantically similar phrasing, not just exact matches.

## Step 2 — Configure the Facebook App

1. In the Meta App Dashboard, add the **Webhooks** product (not Messenger — Messenger is not required for this workflow's DM delivery, since DMs are sent via direct Graph API calls).
2. Select the **Page** object (not User).
3. Set the Callback URL to your n8n **production** webhook URL and a Verify Token of your choice.
4. Click **Verify and Save** — this triggers a `GET` handshake your workflow must already be Active to answer.
5. Subscribe the Page to the **`feed`** field only — no other field is needed for this use case.
6. In Graph API Explorer, generate a **Page Access Token** with these permissions: `pages_show_list`, `pages_read_engagement`, `pages_manage_metadata`, `pages_manage_engagement`, `pages_messaging`.
7. Confirm the subscription actually took effect:
   ```
   GET /{page-id}/subscribed_apps?fields=subscribed_fields
   ```
   `feed` must appear in the response — an empty result means the Page isn't actually subscribed, even if verification passed.

## Step 3 — Build the Workflow in n8n

Build the nodes in this order (see `docs/architecture.md` for the full diagram):

1. **Webhook Trigger** — `multipleMethods: true`, `responseMode: responseNode`, path of your choice
2. **IF — Verify Webhook?** — checks `hub.mode == 'subscribe'` AND `hub.verify_token` matches, connected to the webhook's `GET` output
3. **Respond to Webhook — Verification Response** — returns `hub.challenge` as plain text, connected to the true branch of step 2
4. **Respond to Webhook — Event Received Ack** — returns `"EVENT_RECEIVED"`, connected to the webhook's `POST` output, in parallel with step 5
5. **IF — Is Comment?** — four AND conditions: `field == 'feed'`, `value.item == 'comment'`, `value.verb == 'add'`, and `value.from.id != entry[0].id` (this last condition stops the bot from replying to its own public replies)
6. **AI Agent — Detect Intent** — with an OpenAI Chat Model connected as the language model, a Google Sheets node connected as a tool (reads the `Campaigns` tab), and a Structured Output Parser connected as the output parser
7. **IF — Is Valid Intent?** — branches on `{{ $json.output.isValid }}`
8. **HTTP Request — Send DM** — `POST /me/messages` using the Private Reply API (`recipient.comment_id`, not `recipient.id`), connected from the true branch of step 7
9. **HTTP Request — Post Public Reply** — `POST /{comment_id}/comments`, connected after step 8

## Step 4 — Configure the Structured Output Parser

This step is worth calling out separately because it's the single most common
misconfiguration in this workflow. In the Structured Output Parser node:

1. Set Schema Type to **"Define using JSON Schema"** — not "Generate From JSON Example". The latter treats whatever you paste as sample data rather than a schema, which causes the AI Agent to hallucinate unrelated fields.
2. Paste this schema:
   ```json
   {
     "type": "object",
     "properties": {
       "isValid": { "type": "boolean" },
       "dmMessage": { "type": "string" },
       "publicReply": { "type": "string" }
     },
     "required": ["isValid", "dmMessage", "publicReply"]
   }
   ```
3. Confirm the AI Agent node has its output parser toggle enabled and the parser node is wired to its `ai_outputParser` input — not just placed on the canvas.

## Step 5 — Configure Credentials

In each relevant node, set up credentials:

- **Google Sheets** — OAuth2, sign in with your Google account
- **OpenAI Chat Model** — API key from your LLM provider
- **HTTP Request nodes (Send DM, Post Public Reply)** — Generic Credential Type → Query Auth, storing the Facebook Page Access Token as `access_token`

Never hardcode access tokens directly into node parameters or query strings that get exported in workflow JSON — use n8n's credential system, and use a long-lived Page Access Token (60-day) for anything beyond short testing sessions.

## Step 6 — Test

1. Activate the workflow and confirm the callback URL in the Facebook App points to the **production** webhook URL, not the test URL (test URLs only catch one event per active "Listen" session).
2. Comment a trigger keyword (e.g. "price") on a tracked post — expect a public reply and a private DM within seconds.
3. Comment something irrelevant or negative (e.g. "fake") — expect no reply at all.
4. Since "no reply" looks identical whether the comment was correctly ignored or the workflow silently failed, confirm the negative case via the n8n **Executions** tab: the execution should reach `Is Valid Intent?`, evaluate to `false`, and stop there — not error out earlier.

## Known Limitations

- No conversation memory — each comment is evaluated independently; a follow-up comment from the same user isn't linked to their earlier one.
- Campaign matching depends on the Post ID being manually entered into the Google Sheet after each post goes live.
- Access tokens used during development are short-lived Graph API Explorer tokens; production requires a long-lived Page Access Token with a renewal process.
- The self-reply filter (`from.id != entry[0].id`) assumes a single Page acting as both commenter-filter and sender — if the Page ever comments as itself for reasons unrelated to this bot (e.g. a human admin replying manually), those comments are also silently skipped.

## Maintenance Notes

- If the `Post ID` in the `Campaigns` sheet doesn't exactly match the live webhook payload's `post_id` (page-id_post-id format), the AI Agent's Google Sheets lookup returns no match and the comment is treated as unmatched — always copy the ID from an actual test execution, not from the Facebook UI.
- If DMs stop sending after working previously, check token expiry first — short-lived Graph API Explorer tokens expire in 1–2 hours.
- Facebook Graph API versions deprecate on a rolling schedule; confirm the version used in the HTTP Request node URLs is still supported before relying on this in production.

## Workflow Overview

![n8n workflow canvas](./screenshots/workflow-diagram.png)

## Example Test Output

![Positive test case - DM + public reply](./screenshots/positive-test-case.png)
<!-- ![Negative test case - n8n execution log](./screenshots/negative-test-case.png) -->
