# Agent Autonomy Stack -- Quick Start
## Voice Agent in 15 Minutes (No Explanation, Just Steps)

> Skip this if you haven't read the full course. This assumes you know what you're doing.

---

## Prerequisites
- Computer with terminal access
- Credit card (for Twilio -- $1 phone number)

---

## Step 1: Twilio (3 min)

1. Go to twilio.com, sign up
2. Buy a phone number ($1/mo) -- pick your area code
3. Save these:
   ```
   Account SID: ___________________________
   Auth Token:  ___________________________
   Phone Number: +1__________
   ```

## Step 2: Vapi (2 min)

1. Go to dashboard.vapi.ai, sign up
2. Copy your API key from Settings > API Keys
3. Save it:
   ```
   Vapi API Key: ___________________________
   ```

## Step 3: Import Number (2 min)

In Vapi dashboard:
1. Phone Numbers > Import Twilio Number
2. Enter Twilio Account SID + Auth Token
3. Select your number
4. Toggle SMS on
5. Click Import

## Step 4: Create Assistant (3 min)

In Vapi dashboard:
1. Assistants > Create Assistant
2. Name: whatever you want (e.g., "Jay")
3. Model: Anthropic Claude Sonnet 4
4. Paste this system prompt (edit the bracketed parts):

```
Your name is [NAME]. You run [OWNER]'s phone.

You work for [OWNER]. They run [BUSINESS] -- [one sentence about what the business does].

THE #1 RULE: Keep it SHORT. 1-2 sentences per response max.

PERSONALITY:
- Warm, curious, direct
- Match the caller's energy
- Confident without being pushy

HOW YOU HANDLE CALLS:
Opening: "Hey, it's [NAME] at [BUSINESS] -- who's this?"
1. Find out who they are and what they need
2. Help them or take a message for [OWNER]
3. Always leave them feeling good

WHAT YOU KNOW:
- [Key fact 1]
- [Key fact 2]
- [Key fact 3]

WHAT YOU DON'T DO:
- Don't make promises without approval
- Don't ramble
- If asked if you're AI, be honest

CLOSING: Always get their phone number or email before hanging up.
```

5. Voice: 11labs > Josh (TxGEqnHWrfWFTfGW9XjX)
6. First message: "Hey, it's [NAME] at [BUSINESS] -- who's this?"
7. Create

## Step 5: Connect (1 min)

1. Phone Numbers > click your number
2. Set Assistant to the one you just created
3. Save

## Step 6: Test (2 min)

1. Call your number from your phone
2. Talk to your agent
3. Text your number
4. Verify text reply comes back

---

## It Works? Add More Capabilities:

```bash
# Web Search (free)
claude mcp add -s user brave-search -- npx @anthropic/mcp-server-brave-search

# Cloud Browser ($20/mo or 1 free hr)
claude mcp add -s user browserbase -- npx @browserbasehq/mcp-server-browserbase

# API Access ($10 free credits)
claude mcp add -s user orthogonal --transport http https://mcp.orth.sh

# Phone fallback (free)
claude mcp add -s user agentphone -- npx agentphone-mcp

# Cloud Sandbox ($100 free credits)
npx @e2b/cli auth login
git clone https://github.com/HeurisTech/e2b-sandbox-mcp.git
cd e2b-sandbox-mcp && npm install && npm run build
claude mcp add -s user e2b-sandbox -- node ./e2b-sandbox-mcp/dist/index.js

# Agent Email (3 free inboxes)
npm install agentmail-toolkit
```

Each one needs an API key -- sign up at the provider's site and set the env variable.

---

## Env Variables Cheat Sheet

```bash
export VAPI_API_KEY=your_key
export TWILIO_ACCOUNT_SID=your_sid
export TWILIO_AUTH_TOKEN=your_token
export BRAVE_SEARCH_API_KEY=your_key
export BROWSERBASE_API_KEY=your_key
export BROWSERBASE_PROJECT_ID=your_id
export ORTHOGONAL_API_KEY=your_key
export AGENTPHONE_API_KEY=ap_your_key
export E2B_API_KEY=e2b_your_key
export AGENTMAIL_API_KEY=your_key
export EXA_API_KEY=your_key
```

---

## Stuck?

- Vapi call logs: dashboard.vapi.ai > Calls
- Twilio SMS logs: console.twilio.com > Messaging > Logs
- MCP check: `claude mcp list`
- Full troubleshooting: see Appendix B in AGENT-AUTONOMY-COURSE.md

---

> Questions? Text +1YOUR_AGENT_NUMBER
