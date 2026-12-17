# LinkedIn Post Approval (n8n)

An n8n workflow where AI drafts a LinkedIn post, a second AI reviews it, and **nothing is saved until you approve it by email**.

![Workflow canvas](screenshots/canvas.png)

```
Form (Topic) → Writer Agent → Reviewer Agent → Gmail (send & wait: Approve / Reject) → IF approved?
                                                                                        ├─ true  → Google Sheets: append row
                                                                                        └─ false → nothing is written
```

**Tools:** n8n (self-hosted) · Gmail · Google Sheets · OpenAI chat models (`gpt-4.1-mini` for the Writer, `gpt-4o` for the Reviewer)

## How one run plays out

1. You submit a topic in the n8n form.
2. The **Writer Agent** drafts the post: a hook in line one, 120–150 words, one call to action, at most 3 hashtags.
3. The **Reviewer Agent** scores the draft and rewrites its weakest part, then returns the final post.
4. An email arrives with **Approve / Reject** buttons, and the run waits (up to 1 day).
5. **Approve:** a row is added to the sheet, `Date | Topic | Final Post | Status` → `Approved`.
   **Reject:** the IF node takes the false branch and nothing is written.

## Design decisions

- **Two separate agents.** The Writer and the Reviewer are separate AI Agent nodes, each with its own chat model. One prompt doesn't do both jobs.
- **What the Reviewer judges.** It scores the draft out of 10 on **hook**, **clarity** and **CTA**. It also checks the hard rules: 120–150 words, at most 3 hashtags, no invented statistics.
- **Feedback or rewrite?** The Reviewer rewrites the weakest part and returns **the final post only**, never its scores or notes. That way its output can go straight into the approval email and the sheet.
- **What Reject means.** The post is **dropped**: the false branch of the IF node has nothing connected to it, so only approved posts reach the sheet. If no one answers within 1 day, `approved` is not `true`, so that post is dropped as well.
- **Memory and Tools are left empty** on both agents. Each run is a single topic in and a single post out, so neither agent needs chat history or external actions.

## Nodes

| Node | Type | Key settings |
|---|---|---|
| On form submission | n8n Form Trigger | One required field: `Topic` |
| Writer Agent | AI Agent + OpenAI Chat Model | Prompt: *Define below*, uses `{{ $json.Topic }}` |
| Reviewer Agent | AI Agent + OpenAI Chat Model | Prompt: *Define below*, uses `{{ $json.output }}` |
| Send for Approval | Gmail | *Send message and wait for response*, Response Type: Approval (Approve + Reject), Limit Wait Time: 1 day |
| Approved? | IF | `{{ $json.data.approved }}` → Boolean **is true** |
| LinkedIn Posts | Google Sheets | Append Row: Date, Topic, Final Post, Status = `Approved` |

## Set it up yourself

1. In n8n, go to **Workflows → Import from File** and choose `workflow/linkedin-post-approval.json`.
2. Create these credentials in the n8n credential store. Nothing secret is kept in this repo.
   - **OpenAI API**: for both chat model nodes.
   - **Gmail OAuth2**: needs the Gmail API enabled in your Google Cloud project.
   - **Google Sheets OAuth2**: needs the Google Sheets API and the Google Drive API enabled.
3. Replace the placeholders:
   - `YOUR_EMAIL@gmail.com` in **Send for Approval**.
   - `YOUR_SHEET_URL` in **LinkedIn Posts**. Point it at a sheet whose row 1 is `Date | Topic | Final Post | Status`. The exported mapping uses this sheet's header names, some of which end in a space. If your headers have no trailing space, click refresh on the columns in the Sheets node and map them again.
4. Save, run it, and approve or reject the post in the email.

## Screenshots

| Approval email | After clicking a button |
|---|---|
| ![Approval email](screenshots/approval-email.png) | ![Response page](screenshots/approval-response.png) |

**Approved row in Google Sheets**

![Sheet row](screenshots/sheet-row.png)
