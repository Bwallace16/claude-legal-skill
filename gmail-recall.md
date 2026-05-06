---
name: gmail-recall
description: Search and recall Gmail emails by sender, subject, keywords, date range, or label. Retrieves thread content and summarizes conversations. Use when someone asks to find, look up, recall, or search their email.
version: 1.0.0
tools:
  - mcp__gmail__search_threads
  - mcp__gmail__get_thread
  - mcp__gmail__list_labels
---

# Gmail Recall Skill

Search Gmail and retrieve email content using natural language. Converts user queries into Gmail search syntax, fetches matching threads, and presents results clearly.

## When to Activate

- "Find emails from [person]"
- "Search my email for [topic]"
- "What did [person] say about [topic]?"
- "Show me emails about [subject] from last week"
- "Pull up the thread with [name] about [project]"
- "Do I have any unread emails about [topic]?"
- "Recall the email with the contract from Acme"

---

## Step 1: Parse the User's Query

Extract these elements from the request:

| Element | Examples |
|---------|----------|
| **Sender** | "from John", "from acme.com" |
| **Recipient** | "to Sarah", "I sent to the team" |
| **Subject keywords** | "about the contract", "re: renewal" |
| **Body keywords** | "mentioning invoice #1234" |
| **Date range** | "last week", "in March", "before April 1" |
| **Attachment** | "with a PDF", "with an attachment" |
| **Label/folder** | "in sent", "starred", "unread" |
| **Read status** | "unread", "already read" |

If the query is ambiguous (e.g. "find the email about the deal"), ask one clarifying question: "Do you remember roughly when it was sent or who it was from?"

---

## Step 2: Convert to Gmail Search Syntax

Translate natural language into Gmail query operators before calling `search_threads`.

| Natural Language | Gmail Syntax |
|-----------------|--------------|
| "from John Smith" | `from:john@domain.com` or `from:john` |
| "about the NDA" | `subject:NDA` or `NDA` |
| "last week" | `newer_than:7d` |
| "in March 2025" | `after:2025/03/01 before:2025/04/01` |
| "with attachment" | `has:attachment` |
| "unread" | `is:unread` |
| "in sent folder" | `in:sent` |
| "starred" | `is:starred` |
| "from legal team" | `from:legal` |
| "about contract AND renewal" | `subject:(contract renewal)` |

Combine operators as needed: `from:alice@acme.com subject:contract newer_than:30d`

---

## Step 3: Search and Retrieve

1. Call `search_threads` with the constructed query (default `pageSize: 10`)
2. If zero results: try a broader query (drop date filter or loosen keywords), then report what was tried
3. If results found: display the summary list (Step 4)
4. If user wants to read a specific thread: call `get_thread` with `messageFormat: FULL_CONTENT`
5. If user needs labels: call `list_labels` first to resolve label names to IDs

---

## Step 4: Output Format

### Search Results Summary

```
## Gmail Search Results

**Query:** `from:alice@acme.com subject:contract newer_than:30d`
**Results:** 3 threads found

---

### 1. Re: Contract Renewal — Acme Corp
**From:** Alice Johnson <alice@acme.com>
**Date:** April 28, 2025
**Preview:** "…please review the attached redline before our call on Friday…"
**Labels:** Inbox, Important
**Has attachment:** Yes

---

### 2. Contract Questions
**From:** Alice Johnson <alice@acme.com>
**Date:** April 15, 2025
**Preview:** "…two questions on Section 8 before I can sign off…"
**Labels:** Inbox

---

### 3. Contract Signed — Countersigned Copy
**From:** Alice Johnson <alice@acme.com>
**Date:** April 2, 2025
**Preview:** "…attached is the countersigned copy for your records…"
**Labels:** Inbox
**Has attachment:** Yes

---

*Say "open #1" or "show me the first one" to read the full thread.*
```

---

### Full Thread View

When the user asks to open a thread, show the full conversation:

```
## Thread: Re: Contract Renewal — Acme Corp
**Participants:** Alice Johnson, You, Bob Lee
**Messages:** 4   **Last activity:** April 28, 2025

---

**Alice Johnson** — April 28, 2025 at 2:14 PM
> Hi, please review the attached redline before our call on Friday.
> I've highlighted the liability cap and termination notice in yellow.
> Let me know if you have questions.

---

**You** — April 28, 2025 at 4:02 PM
> Thanks Alice — I'll review tonight and come back with comments.

---

*(2 earlier messages — say "show all" to expand)*
```

---

## Query Construction Examples

| User Says | Gmail Query |
|-----------|------------|
| "emails from Alice last month" | `from:alice newer_than:30d` |
| "unread emails about invoices" | `is:unread subject:invoice` |
| "emails I sent to Bob with attachments" | `in:sent to:bob has:attachment` |
| "anything from acme.com this year" | `from:acme.com after:2025/01/01` |
| "emails mentioning the Apex deal" | `Apex deal` |
| "find the NDA from March" | `subject:NDA after:2025/03/01 before:2025/04/01` |
| "starred emails about budget" | `is:starred budget` |
| "emails with PDF attachments from legal" | `from:legal has:attachment filename:pdf` |
| "threads I haven't read about onboarding" | `is:unread onboarding` |
| "email from Sarah about the meeting agenda" | `from:sarah subject:agenda` |

---

## Pagination

If there are more results than shown (default 10):
- Offer: *"There may be more results — say 'show more' to load the next page."*
- On "show more": call `search_threads` again with the `pageToken` from the previous response

---

## Error Handling

| Situation | Response |
|-----------|----------|
| No results found | "No emails matched `[query]`. Want me to try a broader search?" |
| Too many results (>20) | Suggest narrowing by date or sender |
| Thread ID not found | "I couldn't retrieve that thread — it may have been deleted or moved to trash." |
| Ambiguous sender | Show results from all matching senders, ask user to confirm |
| Label not found | Call `list_labels` to resolve, then retry |

---

## Privacy & Guardrails

- Only search the authenticated user's own Gmail account
- Do not store, log, or repeat email content beyond the current session
- If email contains sensitive data (credentials, PII, legal material), handle with care and do not display more than needed to answer the query
- Always confirm before taking any action beyond reading (e.g., labeling, drafting replies)
