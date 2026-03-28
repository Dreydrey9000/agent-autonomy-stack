# Agent Autonomy Stack — Capability Test Plan

> Tests all 13 capabilities from Shiv Sakhuja's Agent Economy framework.
> Created: 2026-03-28
> Agent: Jay (Your Agent)

## Security Notice

All API keys, tokens, and secrets are stored in environment variables or MCP server configs (`~/.claude.json`). This document uses placeholders:

| Placeholder | Where It Lives |
|-------------|---------------|
| `$VAPI_KEY` | Vapi private key — MCP config or .env |
| `$TWILIO_SID` | Twilio Account SID — MCP config or .env |
| `$TWILIO_AUTH` | Twilio Auth Token — MCP config or .env |
| `$BROWSERBASE_KEY` | Browserbase API key — MCP config |
| `$E2B_API_KEY` | E2B API key — MCP config |
| `$BRAVE_API_KEY` | Brave Search API key — MCP config |
| `$EXA_API_KEY` | Exa API key — MCP config |

Known identifiers (non-secret):
- AgentMail address: `YOUR_AGENTMAIL@agentmail.to`
- Vapi phone number: `+1YOUR_AGENT_NUMBER`
- AgentPhone number: `+1YOUR_FALLBACK_NUMBER`
- Jay's Vapi phone ID: `YOUR_VAPI_PHONE_ID`
- Jay's Vapi assistant ID: `YOUR_VAPI_ASSISTANT_ID`
- Owner's personal number: `+1YOUR_PERSONAL_NUMBER`

---

## Test Summary

| # | Capability | Status | Tests |
|---|-----------|--------|-------|
| 1 | Email | READY | 3 |
| 2 | Phone | READY | 4 |
| 3 | WhatsApp | NEEDS SETUP | 2 |
| 4 | Sandbox/Code Execution | READY | 3 |
| 5 | Browser | READY | 3 |
| 6 | Web Crawling | READY | 4 |
| 7 | Memory | READY | 3 |
| 8 | Payments | BLOCKED | 1 |
| 9 | SaaS Integrations | READY | 2 |
| 10 | API Access | READY | 2 |
| 11 | Voice | READY | 3 |
| 12 | People Search | READY | 3 |
| 13 | Web Search | READY | 4 |

---

## 1. EMAIL — AgentMail

**Provider:** AgentMail MCP (primary), Gmail MCP via Composio (fallback), Apple Mail MCP (fallback #2)

### Test 1.1: Send Email via AgentMail
- **Test name:** agentmail-send
- **What to test:** Agent can send an email from its own inbox.
- **How to test:**
  1. Use AgentMail MCP tool to send an email from `YOUR_AGENTMAIL@agentmail.to` to YOUR_NAME's personal email.
  2. Subject: "AAS Test — AgentMail Send"
  3. Body: "This is an automated test from Jay. Timestamp: {ISO date}"
- **Expected result:** Email arrives in YOUR_NAME's inbox within 60 seconds. No bounce.
- **Status:** READY
- **Provider:** AgentMail MCP

### Test 1.2: Receive and Read Email via AgentMail
- **Test name:** agentmail-receive
- **What to test:** Agent can check its inbox and read new messages.
- **How to test:**
  1. Send a test email TO `YOUR_AGENTMAIL@agentmail.to` from YOUR_NAME's Gmail.
  2. Use AgentMail MCP tool to list inbox messages.
  3. Verify the test email appears and body content can be read.
- **Expected result:** Agent retrieves the email, reads subject + body correctly.
- **Status:** READY
- **Provider:** AgentMail MCP

### Test 1.3: Gmail Fallback Send
- **Test name:** gmail-fallback-send
- **What to test:** If AgentMail is down, agent can fall back to YOUR_NAME's Gmail via Composio.
- **How to test:**
  1. Use `gmail-automation` skill or Gmail MCP to send an email from YOUR_NAME's Gmail.
  2. Subject: "AAS Test — Gmail Fallback"
  3. Send to a secondary email address YOUR_NAME controls.
- **Expected result:** Email sends successfully from YOUR_NAME's Gmail account.
- **Status:** READY
- **Provider:** Gmail MCP (Composio)

---

## 2. PHONE — Vapi + Twilio / AgentPhone

**Provider:** Vapi + Twilio (primary), AgentPhone (fallback)

### Test 2.1: Outbound Voice Call via Vapi
- **Test name:** vapi-outbound-call
- **What to test:** Jay can place an outbound phone call.
- **How to test:**
  1. Call Vapi API: `POST https://api.vapi.ai/call/phone`
  2. Headers: `Authorization: Bearer $VAPI_KEY`
  3. Body:
     ```json
     {
       "assistantId": "YOUR_VAPI_ASSISTANT_ID",
       "phoneNumberId": "YOUR_VAPI_PHONE_ID",
       "customer": { "number": "+1YOUR_PERSONAL_NUMBER" }
     }
     ```
  4. Jay should call YOUR_NAME's phone and speak.
- **Expected result:** YOUR_NAME's phone rings. Jay introduces himself. Call lasts at least 10 seconds. Vapi call log shows status `ended` (not `failed`).
- **Status:** READY
- **Provider:** Vapi API

### Test 2.2: Inbound Voice Call via Vapi
- **Test name:** vapi-inbound-call
- **What to test:** Jay answers when someone calls his number.
- **How to test:**
  1. Call `+1YOUR_AGENT_NUMBER` from YOUR_NAME's personal phone.
  2. Jay should pick up and respond conversationally.
- **Expected result:** Jay answers within 3 rings, responds to speech, conversation flows naturally.
- **Status:** READY
- **Provider:** Vapi + Twilio

### Test 2.3: SMS Send via Twilio
- **Test name:** twilio-sms-send
- **What to test:** Jay can send an SMS from his phone number.
- **How to test:**
  1. Call Twilio API: `POST https://api.twilio.com/2010-04-01/Accounts/$TWILIO_SID/Messages.json`
  2. Auth: Basic `$TWILIO_SID:$TWILIO_AUTH`
  3. Body: `From=+1YOUR_AGENT_NUMBER&To=+1YOUR_PERSONAL_NUMBER&Body=AAS Test — SMS from Jay. Timestamp: {ISO date}`
- **Expected result:** YOUR_NAME receives the SMS on his personal phone within 30 seconds.
- **Status:** READY
- **Provider:** Twilio API

### Test 2.4: AgentPhone Fallback Voice Call
- **Test name:** agentphone-outbound-call
- **What to test:** Fallback voice provider works if Vapi is down.
- **How to test:**
  1. Use `mcp__agentphone__make_call` MCP tool.
  2. Call YOUR_NAME's number `+1YOUR_PERSONAL_NUMBER` from `+1YOUR_FALLBACK_NUMBER`.
  3. Agent should speak a test greeting.
- **Expected result:** YOUR_NAME's phone rings from the AgentPhone number. Call connects and agent speaks.
- **Status:** READY
- **Provider:** AgentPhone MCP

---

## 3. WHATSAPP — Not Yet Wired

**Provider:** Kapso (installed), WhatsApp Business API via Composio (installed), Twilio WhatsApp (to wire)

### Test 3.1: WhatsApp Message via Kapso
- **Test name:** kapso-whatsapp-send
- **What to test:** Agent can send a WhatsApp message through Kapso workflow.
- **How to test:**
  1. Use `automate-whatsapp` skill to trigger a Kapso workflow.
  2. Send a test message to YOUR_NAME's WhatsApp number.
- **Expected result:** YOUR_NAME receives the WhatsApp message.
- **Status:** NEEDS SETUP — Kapso workflow needs a WhatsApp-connected phone number configured. No verified sender yet.
- **Provider:** Kapso MCP

### Test 3.2: WhatsApp via Composio
- **Test name:** composio-whatsapp-send
- **What to test:** Fallback WhatsApp send via Composio integration.
- **How to test:**
  1. Use `whatsapp-automation` skill to send a message.
  2. Target: YOUR_NAME's WhatsApp number.
- **Expected result:** Message delivered to YOUR_NAME's WhatsApp.
- **Status:** NEEDS SETUP — WhatsApp Business API requires Meta Business verification and approved message templates.
- **Provider:** WhatsApp Business API (Composio)

---

## 4. SANDBOX / CODE EXECUTION — E2B

**Provider:** E2B MCP (primary), Vercel Sandbox (fallback), mac-use-mcp (local)

### Test 4.1: Execute Python in E2B Sandbox
- **Test name:** e2b-python-exec
- **What to test:** Agent can spin up a cloud sandbox and run code.
- **How to test:**
  1. Use E2B MCP tools to create a sandbox.
  2. Execute: `print("Hello from E2B sandbox. 2+2 =", 2+2)`
  3. Capture stdout.
  4. Destroy sandbox.
- **Expected result:** Output contains `Hello from E2B sandbox. 2+2 = 4`. Sandbox created and destroyed cleanly.
- **Status:** READY
- **Provider:** E2B MCP

### Test 4.2: Install Package and Run in E2B
- **Test name:** e2b-package-install
- **What to test:** Sandbox can install pip packages and use them.
- **How to test:**
  1. Create E2B sandbox.
  2. Run: `pip install requests && python -c "import requests; print(requests.get('https://httpbin.org/ip').json())"`
  3. Capture output.
- **Expected result:** Output shows a JSON object with an `origin` IP field. No errors.
- **Status:** READY
- **Provider:** E2B MCP

### Test 4.3: File Read/Write in E2B
- **Test name:** e2b-file-ops
- **What to test:** Agent can create, write, and read files inside the sandbox.
- **How to test:**
  1. Create E2B sandbox.
  2. Write file: `/tmp/test.txt` with content `"AAS capability test"`
  3. Read file back.
  4. Verify contents match.
- **Expected result:** File read returns exact string that was written.
- **Status:** READY
- **Provider:** E2B MCP

---

## 5. BROWSER — Browserbase

**Provider:** Browserbase MCP (cloud), Playwright MCP (local), Chrome DevTools MCP (local)

### Test 5.1: Navigate and Screenshot via Browserbase
- **Test name:** browserbase-navigate-screenshot
- **What to test:** Cloud browser can load a page and take a screenshot.
- **How to test:**
  1. Use `mcp__browserbase__browserbase_session_create` to create a session.
  2. Use `mcp__browserbase__browserbase_stagehand_navigate` to go to `https://example.com`.
  3. Use `mcp__browserbase__browserbase_screenshot` to capture the page.
  4. Use `mcp__browserbase__browserbase_session_close` to clean up.
- **Expected result:** Screenshot shows the Example Domain page. Session creates and closes without error.
- **Status:** READY
- **Provider:** Browserbase MCP

### Test 5.2: Extract Text via Browserbase
- **Test name:** browserbase-extract
- **What to test:** Agent can read page content from a cloud browser.
- **How to test:**
  1. Create Browserbase session.
  2. Navigate to `https://example.com`.
  3. Use `mcp__browserbase__browserbase_stagehand_extract` to extract the page heading.
  4. Close session.
- **Expected result:** Extracted text contains "Example Domain".
- **Status:** READY
- **Provider:** Browserbase MCP

### Test 5.3: Local Playwright Fallback
- **Test name:** playwright-local-navigate
- **What to test:** Local browser automation works as fallback.
- **How to test:**
  1. Use Chrome DevTools MCP: `mcp__plugin_chrome-devtools-mcp_chrome-devtools__navigate_page` to `https://example.com`.
  2. Use `mcp__plugin_chrome-devtools-mcp_chrome-devtools__take_snapshot` to get DOM.
- **Expected result:** DOM snapshot contains "Example Domain" text.
- **Status:** READY
- **Provider:** Chrome DevTools MCP (Playwright)

---

## 6. WEB CRAWLING — Firecrawl, Tavily, etc.

**Provider:** Firecrawl MCP (primary), Tavily MCP (fallback), Exa MCP (fallback #2), WebFetch (basic)

### Test 6.1: Scrape Page via Firecrawl
- **Test name:** firecrawl-scrape
- **What to test:** Agent can scrape a webpage and get clean markdown.
- **How to test:**
  1. Use `mcp__claude_ai_Firecrawl_MCP__firecrawl_scrape` with URL `https://example.com`.
  2. Format: markdown.
- **Expected result:** Returns clean markdown containing "Example Domain" heading and paragraph text.
- **Status:** READY
- **Provider:** Firecrawl MCP

### Test 6.2: Crawl Multi-Page via Firecrawl
- **Test name:** firecrawl-crawl
- **What to test:** Agent can crawl multiple pages from a site.
- **How to test:**
  1. Use `mcp__claude_ai_Firecrawl_MCP__firecrawl_crawl` on `https://docs.e2b.dev` with limit 3.
  2. Check crawl status.
- **Expected result:** Returns content from 2-3 pages. No errors.
- **Status:** READY
- **Provider:** Firecrawl MCP

### Test 6.3: Extract Structured Data via Tavily
- **Test name:** tavily-extract
- **What to test:** Agent can extract content from a URL using Tavily.
- **How to test:**
  1. Use `mcp__tavily__tavily_extract` on `https://example.com`.
- **Expected result:** Returns extracted text content from the page.
- **Status:** READY (if credits available; Tavily credits were noted as exhausted)
- **Provider:** Tavily MCP

### Test 6.4: Basic Fetch via WebFetch
- **Test name:** webfetch-basic
- **What to test:** Built-in WebFetch can retrieve a page.
- **How to test:**
  1. Use `WebFetch` tool on `https://httpbin.org/ip`.
- **Expected result:** Returns JSON with an `origin` field containing an IP address.
- **Status:** READY
- **Provider:** WebFetch (built-in)

---

## 7. MEMORY — Claude Code Memory System

**Provider:** Super Memory MCP (primary), Claude file-based memory (built-in), People Hub (specialized)

### Test 7.1: Store and Retrieve via Super Memory
- **Test name:** supermemory-store-retrieve
- **What to test:** Agent can save a memory and recall it later.
- **How to test:**
  1. Use `mcp__claude_ai_Super_Memory__addMemory` to store: "AAS test memory — the capital of France is Paris. Stored at {timestamp}."
  2. Use `mcp__claude_ai_Super_Memory__search` to query: "What is the capital of France?"
- **Expected result:** Search returns the stored memory with the correct timestamp.
- **Status:** READY
- **Provider:** Super Memory MCP

### Test 7.2: File-Based Memory Persistence
- **Test name:** claude-memory-file
- **What to test:** Claude's file-based memory (MEMORY.md) persists across sessions.
- **How to test:**
  1. Read `/Users/YOUR_USERNAME/.claude/projects/-Users-YOUR_USERNAME/memory/MEMORY.md`.
  2. Verify it contains project entries and feedback entries.
  3. Confirm the file is non-empty and structured.
- **Expected result:** MEMORY.md exists, contains structured entries, and is accessible.
- **Status:** READY
- **Provider:** Claude Code memory system (built-in)

### Test 7.3: People Hub Profile Read
- **Test name:** people-hub-read
- **What to test:** People Hub relationship memory is accessible.
- **How to test:**
  1. List files in `~/My Apps/people-hub/people/`.
  2. Read any existing profile JSON file.
  3. Verify it has structured fields (name, relationship, intel).
- **Expected result:** At least one profile exists and contains structured relationship data.
- **Status:** READY
- **Provider:** People Hub (file-based)

---

## 8. PAYMENTS — Deliberately Held

**Provider:** Stripe (planned), requires Security Council review

### Test 8.1: Stripe Connection Check
- **Test name:** stripe-connection-verify
- **What to test:** Verify Stripe keys exist and can authenticate (read-only).
- **How to test:**
  1. This test is BLOCKED until Security Council approves payment wiring.
  2. When approved: Use `stripe:stripe-best-practices` skill to verify integration plan.
- **Expected result:** N/A — blocked by design.
- **Status:** BLOCKED — Requires Security Council review before wiring any payment capability. This is intentional.
- **Provider:** Stripe (not yet wired)

---

## 9. SAAS INTEGRATIONS — Orthogonal (Composio + Native MCPs)

**Provider:** Multiple Composio integrations, native MCP servers

### Test 9.1: Notion Integration
- **Test name:** notion-integration-test
- **What to test:** Agent can read/write to Notion via MCP.
- **How to test:**
  1. Use `mcp__claude_ai_Notion__notion-search` to search for "test" in the workspace.
  2. Verify results return without auth errors.
- **Expected result:** Returns search results (even if empty). No authentication errors.
- **Status:** READY
- **Provider:** Notion MCP

### Test 9.2: GitHub Integration
- **Test name:** github-integration-test
- **What to test:** Agent can interact with GitHub repos.
- **How to test:**
  1. Use `mcp__github__search_repositories` to search for "agent-autonomy-stack".
  2. Verify results return.
- **Expected result:** Returns repository search results without auth errors.
- **Status:** READY
- **Provider:** GitHub MCP

---

## 10. API ACCESS — Orthogonal

**Provider:** WebFetch (built-in), Firecrawl, direct HTTP via code execution

### Test 10.1: Direct API Call via WebFetch
- **Test name:** api-direct-call
- **What to test:** Agent can call arbitrary REST APIs.
- **How to test:**
  1. Use `WebFetch` to GET `https://httpbin.org/get?test=autonomy-stack`.
- **Expected result:** Returns JSON with `args.test` equal to `"autonomy-stack"`.
- **Status:** READY
- **Provider:** WebFetch (built-in)

### Test 10.2: API Call via E2B Sandbox
- **Test name:** api-via-sandbox
- **What to test:** Agent can make authenticated API calls from an isolated sandbox.
- **How to test:**
  1. Create E2B sandbox.
  2. Run Python: `import urllib.request; print(urllib.request.urlopen('https://httpbin.org/ip').read().decode())`
- **Expected result:** Returns JSON with an IP address. Proves sandbox has internet access.
- **Status:** READY
- **Provider:** E2B MCP

---

## 11. VOICE — Vapi (Jay Assistant)

**Provider:** Vapi (primary), AgentPhone (fallback), ElevenLabs TTS (synthesis)

### Test 11.1: Vapi Assistant Health Check
- **Test name:** vapi-assistant-health
- **What to test:** Jay's Vapi assistant is active and responding.
- **How to test:**
  1. Call Vapi API: `GET https://api.vapi.ai/assistant/YOUR_VAPI_ASSISTANT_ID`
  2. Headers: `Authorization: Bearer $VAPI_KEY`
- **Expected result:** Returns 200 with assistant config. `name` field present. `status` is not `disabled`.
- **Status:** READY
- **Provider:** Vapi API

### Test 11.2: Vapi Call Logs
- **Test name:** vapi-call-logs
- **What to test:** Recent call history is accessible and shows successful calls.
- **How to test:**
  1. Call Vapi API: `GET https://api.vapi.ai/call?limit=5`
  2. Headers: `Authorization: Bearer $VAPI_KEY`
- **Expected result:** Returns array of recent calls. At least one call has `status: "ended"` (not all `failed`).
- **Status:** READY
- **Provider:** Vapi API

### Test 11.3: AgentPhone Voice List
- **Test name:** agentphone-voices
- **What to test:** AgentPhone fallback has voices available.
- **How to test:**
  1. Use `mcp__agentphone__list_voices` MCP tool.
- **Expected result:** Returns a list of available voice options.
- **Status:** READY
- **Provider:** AgentPhone MCP

---

## 12. PEOPLE SEARCH — Exa, Search Tools

**Provider:** Exa MCP (primary), various search MCPs

### Test 12.1: People Search via Exa
- **Test name:** exa-people-search
- **What to test:** Agent can find information about a person.
- **How to test:**
  1. Use `mcp__exa__web_search_exa` with query: `"Shiv Sakhuja" agent infrastructure`.
  2. Request: content highlights, 5 results.
- **Expected result:** Returns results mentioning Shiv Sakhuja and agent economy/infrastructure content.
- **Status:** READY
- **Provider:** Exa MCP

### Test 12.2: LinkedIn People Search via Tavily
- **Test name:** tavily-people-search
- **What to test:** Agent can find professional profiles.
- **How to test:**
  1. Use `mcp__tavily__tavily_search` with query: `"Shiv Sakhuja" site:linkedin.com`.
- **Expected result:** Returns LinkedIn profile or mentions. No auth errors.
- **Status:** READY
- **Provider:** Tavily MCP

### Test 12.3: GitHub User Search
- **Test name:** github-people-search
- **What to test:** Agent can find developers by username or profile.
- **How to test:**
  1. Use `mcp__github__search_users` with query: `shiv`.
- **Expected result:** Returns user profiles matching the query.
- **Status:** READY
- **Provider:** GitHub MCP

---

## 13. WEB SEARCH — Brave, Tavily, Firecrawl, Perplexity, etc.

**Provider:** Brave (primary), Tavily (fallback), Firecrawl Search (fallback #2), Perplexity (deep), Gemini (Google), WebSearch (built-in)

### Test 13.1: Brave Web Search
- **Test name:** brave-web-search
- **What to test:** Primary web search returns results.
- **How to test:**
  1. Use `mcp__brave-search__brave_web_search` with query: `"agent economy framework" 2026`.
- **Expected result:** Returns 5+ web results with titles, URLs, and snippets.
- **Status:** READY
- **Provider:** Brave Search MCP

### Test 13.2: Firecrawl Search
- **Test name:** firecrawl-search
- **What to test:** Firecrawl search as alternative web search.
- **How to test:**
  1. Use `mcp__claude_ai_Firecrawl_MCP__firecrawl_search` with query: `"e2b sandbox code execution"`.
- **Expected result:** Returns search results with URLs and content snippets.
- **Status:** READY
- **Provider:** Firecrawl MCP

### Test 13.3: Perplexity Search
- **Test name:** perplexity-search
- **What to test:** Perplexity MCP returns AI-enhanced search results.
- **How to test:**
  1. Use `mcp__perplexity__search` with query: `"What is Browserbase and how does it work?"`.
- **Expected result:** Returns a coherent, sourced answer about Browserbase.
- **Status:** READY
- **Provider:** Perplexity MCP

### Test 13.4: Gemini Google Search
- **Test name:** gemini-google-search
- **What to test:** Google search via Gemini grounding works.
- **How to test:**
  1. Use `mcp__gemini-grounding__google_search` with query: `"Vapi AI voice assistant platform"`.
- **Expected result:** Returns Google search results with titles and URLs.
- **Status:** READY
- **Provider:** Gemini Grounding MCP

---

## Quick-Run Test Script

Copy-paste these commands to test each API-testable capability. Run from terminal.

> All commands use environment variable placeholders. Set them first:
> ```bash
> export VAPI_KEY="your-vapi-private-key"
> export TWILIO_SID="your-twilio-sid"
> export TWILIO_AUTH="your-twilio-auth-token"
> ```

### 1. Email — AgentMail
```bash
# AgentMail is tested via MCP tools inside Claude Code.
# Run in Claude Code: "Send a test email from YOUR_AGENTMAIL@agentmail.to to my personal email"
echo "Test 1.1: Run via Claude Code MCP — AgentMail send"
```

### 2. Phone — Vapi Outbound Call
```bash
# Test 2.1: Trigger outbound call from Jay to YOUR_NAME
curl -s -X POST https://api.vapi.ai/call/phone \
  -H "Authorization: Bearer $VAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "YOUR_VAPI_ASSISTANT_ID",
    "phoneNumberId": "YOUR_VAPI_PHONE_ID",
    "customer": { "number": "+1YOUR_PERSONAL_NUMBER" }
  }' | python3 -m json.tool
```

### 2b. Phone — Twilio SMS
```bash
# Test 2.3: Send SMS from Jay's number
curl -s -X POST "https://api.twilio.com/2010-04-01/Accounts/$TWILIO_SID/Messages.json" \
  -u "$TWILIO_SID:$TWILIO_AUTH" \
  -d "From=+1YOUR_AGENT_NUMBER" \
  -d "To=+1YOUR_PERSONAL_NUMBER" \
  -d "Body=AAS Test — SMS from Jay. Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)" | python3 -m json.tool
```

### 4. Sandbox — E2B
```bash
# E2B is tested via MCP tools inside Claude Code.
# Run in Claude Code: "Create an E2B sandbox, run print('hello from sandbox'), then destroy it"
echo "Test 4.1: Run via Claude Code MCP — E2B sandbox"
```

### 5. Browser — Browserbase
```bash
# Browserbase is tested via MCP tools inside Claude Code.
# Run in Claude Code: "Create a Browserbase session, navigate to example.com, take a screenshot, close session"
echo "Test 5.1: Run via Claude Code MCP — Browserbase"
```

### 6. Web Crawling — Firecrawl
```bash
# Run in Claude Code: "Scrape https://example.com with Firecrawl and show me the markdown"
echo "Test 6.1: Run via Claude Code MCP — Firecrawl scrape"
```

### 7. Memory — Super Memory
```bash
# Run in Claude Code: "Store 'AAS test memory — Paris is the capital of France' in Super Memory, then search for 'capital of France'"
echo "Test 7.1: Run via Claude Code MCP — Super Memory"
```

### 10. API Access — Direct
```bash
# Test 10.1: Direct API call
curl -s https://httpbin.org/get?test=autonomy-stack | python3 -m json.tool
```

### 11. Voice — Vapi Assistant Health
```bash
# Test 11.1: Check Jay's assistant is alive
curl -s https://api.vapi.ai/assistant/YOUR_VAPI_ASSISTANT_ID \
  -H "Authorization: Bearer $VAPI_KEY" | python3 -m json.tool

# Test 11.2: Recent call logs
curl -s "https://api.vapi.ai/call?limit=5" \
  -H "Authorization: Bearer $VAPI_KEY" | python3 -m json.tool
```

### 12. People Search — Exa
```bash
# Run in Claude Code: "Search Exa for 'Shiv Sakhuja agent infrastructure'"
echo "Test 12.1: Run via Claude Code MCP — Exa search"
```

### 13. Web Search — Brave
```bash
# Run in Claude Code: "Search Brave for 'agent economy framework 2026'"
echo "Test 13.1: Run via Claude Code MCP — Brave search"
```

---

## Full Automated Smoke Test (Run in Claude Code)

Paste this prompt into Claude Code to run all MCP-testable capabilities in sequence:

```
Run a quick smoke test of all 13 Agent Autonomy Stack capabilities:

1. EMAIL: Send a test email via AgentMail from YOUR_AGENTMAIL@agentmail.to
2. PHONE: Check Vapi assistant health (GET assistant endpoint)
3. WHATSAPP: Skip (not wired)
4. SANDBOX: Create an E2B sandbox, run "print('hello')", destroy it
5. BROWSER: Create Browserbase session, navigate to example.com, screenshot, close
6. WEB CRAWL: Firecrawl scrape example.com
7. MEMORY: Store and retrieve a test memory via Super Memory
8. PAYMENTS: Skip (blocked)
9. SAAS: Search Notion workspace for "test"
10. API: WebFetch https://httpbin.org/ip
11. VOICE: List AgentPhone voices
12. PEOPLE SEARCH: Exa search for "Shiv Sakhuja"
13. WEB SEARCH: Brave search for "agent economy"

Report pass/fail for each.
```

---

## Capability Gap Tracker

| Capability | Gap | Action Needed | Priority |
|-----------|-----|---------------|----------|
| WhatsApp | No verified sender number | Configure Kapso with WhatsApp Business number OR set up Twilio WhatsApp sandbox | MEDIUM |
| Payments | Deliberately held | Schedule Security Council review when ready to wire Stripe | LOW (by design) |
| Tavily | Credits exhausted | Replenish Tavily API credits or confirm free tier status | LOW |
| E2B | MCP wired but untested | Run Test 4.1 to confirm sandbox creation works end-to-end | HIGH |
| Browserbase | MCP wired but untested | Run Test 5.1 to confirm cloud browser sessions work | HIGH |
