# Gmail Jobs/Careers Bot — Diagnosis & Fix Handoff

**Project:** "Now and Forever — Gmail Jobs / Careers Bot" (Google Apps Script)
**Project URL:** https://script.google.com/home/projects/1VOw63XCTD0ZbT6cx3lreNkEMlXTHCPdArf2Kk2PHOMTXjKUnmx1CM4ts/edit
**Signed-in account:** careers@nowandforever.com
**Issue reported:** Bot is not auto-sending email replies
**Date diagnosed:** Jun 5, 2026

---

## TL;DR
The trigger and code are fine. The bot fails to send because the script's
**granted OAuth authorization is missing the `script.external_request` scope**,
so the call to the Claude API (`UrlFetchApp.fetch()`) throws on every email.
**Fix = re-authorize the script** so the token picks up the scope already
declared in the manifest.

---

## Root Cause
- The main worker `checkAndReplyEmails()` runs on a time-based trigger every 5 min.
- For each unread thread it calls `getClaudeReply()`, which uses `UrlFetchApp.fetch()`
  to hit the Anthropic API.
- That call fails with:
  > `ERROR processing thread: You do not have permission to call UrlFetchApp.fetch.`
  > `Required permissions: https://www.googleapis.com/auth/script.external_request`
- The error is caught inside a per-thread `try/catch`, so the run still reports
  **"Completed"** and the trigger shows a **0% error rate** — which is why it
  *looked* healthy while silently sending nothing.

## Evidence
- **Triggers page:** 1 trigger, Time-based, function `checkAndReplyEmails`,
  0% error rate, last run Jun 5, 2026 1:15 PM. → Trigger is installed and firing.
- **Executions log:** every Time-Driven run "Completed", but logs repeat the
  `UrlFetchApp.fetch` permission error for each processed thread.
- **Manifest (`appsscript.json`)** DOES declare the needed scope:
  ```json
  "oauthScopes": [
    "https://www.googleapis.com/auth/gmail.modify",
    "https://www.googleapis.com/auth/gmail.send",
    "https://www.googleapis.com/auth/gmail.labels",
    "https://www.googleapis.com/auth/script.external_request",
    "https://www.googleapis.com/auth/script.scriptapp"
  ]
  ```
  The scope was almost certainly added to the manifest **after** the last
  authorization, so the existing token does not cover it.

---

## The Fix (re-authorize)
1. Open the editor: Extensions → Apps Script (or the project URL above).
2. In the toolbar function dropdown, select **`authorize`** (the project has a
   helper function for this) — or any function, e.g. `checkAndReplyEmails`.
3. Click **▶ Run**.
4. Google will show an authorization/consent screen. **Sign in as
   careers@nowandforever.com and click "Allow"**, granting the
   "Connect to an external service" permission.
   - If a "Google hasn't verified this app" warning appears, click
     **Advanced → Go to (project) (unsafe)** since it's your own script.
5. After consent, the bot will start sending replies on the next 5-min trigger
   cycle. Run `checkAndReplyEmails` once manually to verify.

> Note: This OAuth consent step must be done by a human — it cannot be
> completed by the assistant.

### How to verify it worked
- Re-run `checkAndReplyEmails` manually, then check the Executions log.
- Success: log lines say `Replied to <sender>` with no more `UrlFetchApp.fetch` errors.

---

## ⚠️ Security Note (recommended cleanup)
- `Code.gs` line 12 contains a **hardcoded Anthropic API key in plaintext**.
  Anyone with edit access to the project can read it.
- **Recommended:** rotate that key, then store it in **Script Properties**
  (Project Settings → Script Properties) and read via:
  `PropertiesService.getScriptProperties().getProperty('ANTHROPIC_API_KEY')`

---

## Quick Reference — Key Functions in Code.gs
| Line | Function | Purpose |
|------|----------|---------|
| 154  | `checkAndReplyEmails()` | Main worker; runs on trigger |
| 210  | `buildConversationHistory()` | Builds thread context |
| 250  | `getClaudeReply()` | Calls Claude API via UrlFetchApp ← **fails here** |
| 295  | `forwardToEscalation()` | Forwards to escalation email |
| 322  | `ensureLabelsExist()` | Creates labels |
| 338  | `createTrigger()` | Installs 5-min time trigger (correct) |
| 349  | `deleteTriggers()` | Removes triggers |
| 363  | `authorize()` | Run this to trigger the consent screen |

## Status
- [ ] Re-authorize script (grants `script.external_request`) — **action needed**
- [ ] Verify a reply sends after re-auth
- [ ] (Recommended) Rotate API key + move to Script Properties
