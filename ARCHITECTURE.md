# Architecture — Facebook Comment-to-DM Automation

## Overview

This system listens for new comments on a Facebook Page's posts via the Graph
API webhook, uses an AI agent to classify buying intent, and — only when
intent is genuine — automatically sends a personalized private DM and a
public comment reply in real time. Irrelevant, spam, or negative comments
receive no response at all.

The system is built entirely in n8n and uses an OpenAI-compatible LLM for
intent classification and reply generation.

## System Diagram

```mermaid
flowchart TD
    A[Webhook Trigger<br/>Facebook Page events] --> B{HTTP Method?}
    B -- GET --> C[IF: Verify Webhook?<br/>hub.mode + hub.verify_token]
    C -- true --> D[Respond: hub.challenge]
    C -- false --> Z1[No response]
    B -- POST --> E[Respond: EVENT_RECEIVED<br/>immediate 200 ack]
    B -- POST --> F[IF: Is Comment?<br/>field=feed AND item=comment<br/>AND verb=add AND from.id ≠ Page ID]
    F -- false --> Z2[No action]
    F -- true --> G[AI Agent: Detect Intent<br/>+ Google Sheets tool<br/>+ Structured Output Parser]
    G --> H{IF: Is Valid Intent?}
    H -- false --> Z3[No action - spam/irrelevant/negative]
    H -- true --> I[HTTP Request: Send DM<br/>Private Reply API]
    I --> J[HTTP Request: Post Public Reply<br/>Comments API]
```

## Component Breakdown

| # | Component | Type | Responsibility |
|---|---|---|---|
| 1 | Facebook Webhook | n8n Trigger (Webhook) | Single endpoint handling both `GET` (Facebook's verification handshake) and `POST` (live Page events) on the same URL |
| 2 | Verify Webhook? | IF | Checks `hub.mode == 'subscribe'` AND `hub.verify_token` matches the configured secret — only runs on the `GET` branch |
| 3 | Respond: hub.challenge | Respond to Webhook | Echoes Facebook's `hub.challenge` value back as plain text, proving the endpoint is live and correctly implemented |
| 4 | Respond: EVENT_RECEIVED | Respond to Webhook | Immediately acknowledges every `POST` event with a 200, in parallel with processing — required because `responseMode: responseNode` needs a response node on every branch, and AI processing is too slow to rely on for the ack itself |
| 5 | Is Comment? | IF | Four AND conditions: event is a `feed` change, `item == comment`, `verb == add`, and the commenter's ID is **not** the Page's own ID — this last condition prevents the bot from re-triggering on its own public replies (see Known Limitations / Challenges) |
| 6 | AI Agent (Detect Intent) | LangChain Agent + Google Sheets Tool + Structured Output Parser | Reads the `Campaigns` sheet to match the post's campaign, classifies the comment (greeting / genuine request / irrelevant-spam-negative), and drafts a DM + public reply in the target language. Output is constrained to a strict JSON schema (`isValid`, `dmMessage`, `publicReply`) |
| 7 | Is Valid Intent? | IF | Branches on `output.isValid` — `false` ends the workflow with no further action, per spec |
| 8 | Send DM | HTTP Request | `POST /me/messages` using the **Private Reply API** (`recipient.comment_id`), not the standard Send API — required because the commenter has no open 24-hour messaging window with the Page |
| 9 | Post Public Reply | HTTP Request | `POST /{comment_id}/comments`, posting the AI-drafted public reply under the original comment |

## Data Sources & External Services

| Service | Purpose | Tier Used |
|---|---|---|
| Facebook Graph API (Webhooks) | Real-time Page comment events | Free (Standard Access permissions) |
| OpenAI-compatible LLM | Intent classification + reply generation | Pay-as-you-go (GPT-4o-mini / GPT-5-mini class model) |
| Google Sheets | Campaign config (Post ID → trigger keywords → resource link) | Free (Google account) |
| Facebook Graph API (Messaging + Comments) | DM delivery + public reply delivery | Free (Standard Access permissions) |

## Design Decisions & Known Limitations

- **Campaign matching is sheet-driven, not hardcoded.** The `Campaigns` sheet
  is the single source of truth for which post maps to which resource link
  and trigger keywords — new campaigns are added by editing the sheet, not
  the workflow.
- **Self-reply loop prevention is mandatory, not optional.** Because the
  bot's own public replies are themselves new `feed`/`comment` webhook
  events, the `Is Comment?` node's fourth condition (`from.id ≠ Page ID`) is
  what stops the workflow from replying to itself indefinitely. This was
  discovered and fixed during testing — see the README's "Challenges Solved"
  section.
- **Private Reply API is used deliberately, not the standard Send API.**
  A commenter who has never messaged the Page has no active 24-hour
  messaging window, so `recipient: { id: <PSID> }` fails. `recipient: {
  comment_id: <comment_id> }` is exempt from that restriction.
- **Output shape is strictly schema-enforced.** Leaving the Structured
  Output Parser on "Generate from JSON Example" instead of "Define using
  JSON Schema" previously caused the AI Agent to hallucinate unrelated
  fields or nest real data inside a schema-shaped wrapper. The manual JSON
  Schema mode removes that ambiguity.
- **No conversation memory.** Each comment is evaluated independently; a
  follow-up comment from the same user is not linked to their earlier one in
  this version.
- **Access tokens used during development are short-lived** (Graph API
  Explorer tokens). Production deployment requires a long-lived Page Access
  Token (60-day) with a renewal process, stored as an n8n credential — never
  hardcoded in the workflow JSON.
- **Comment ID and Post ID must be captured from the live webhook payload**,
  not assumed from the Facebook UI URL — the two do not always match the
  format shown in Business Suite, and mismatches cause silent lookup
  failures in the AI Agent's Google Sheets tool call.
