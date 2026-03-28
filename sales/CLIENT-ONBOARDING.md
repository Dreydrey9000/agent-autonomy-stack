# Client Onboarding -- Agent Setup as a Service

> Step-by-step process from "they paid" to "their agent is live."

---

## Phase 1: Pre-Kickoff (Before the Intake Call)

### What You Need From the Client

Send this checklist immediately after payment clears.

---

**Subject: Your AI Agent Setup -- Quick Info Needed**

Hey [name],

Payment received. Let's get your agent live. I need a few things from you before we hop on a call:

1. **Business name** (exactly how you want the agent to say it)
2. **What your business does** (2-3 sentences -- what would you tell someone at a party?)
3. **Your services/products** (list them out -- pricing optional but helpful)
4. **Business hours** (when are you available for callbacks?)
5. **Your top 5 FAQs** (the questions callers ask most often)
6. **How you want urgent calls handled** (text you? Email? Transfer to your cell?)
7. **Anything the agent should NEVER say** (pricing commitments, guarantees, competitor mentions, etc.)
8. **Preferred area code for the number** (or transfer an existing number -- we'll discuss)

Optional but useful:
- Your website URL (so the agent can reference accurate info)
- Your tone preference: casual, professional, somewhere in between
- Any specific phrases or greetings you want used

Reply with whatever you have. We'll fill in the gaps on our call.

-- YOUR_NAME

---

### Pre-Call Prep

Before the intake call, review what the client sent and:

- [ ] Visit their website -- note services, pricing, tone, brand voice
- [ ] Check their Google reviews -- see what customers say, common complaints, common praise
- [ ] Identify their industry's missed-call cost (reference ROI-CALCULATOR.md)
- [ ] Draft a rough personality outline based on their info
- [ ] Have Twilio open -- ready to buy a number in their preferred area code

---

## Phase 2: Intake Call (Pro + Enterprise Only)

**Duration:** 30 minutes
**Starter tier skips this** -- build from the pre-call questionnaire alone.

### Intake Call Agenda

**Minutes 1-5: Rapport**
- How's business going? What are you working on?
- What made you pull the trigger on this?

**Minutes 5-15: Business Deep-Dive**
- Walk me through a typical customer call. What do they ask?
- What's your #1 frustration with missed calls right now?
- When someone calls and you CAN'T answer, what's the ideal outcome?
- Are there calls the agent should NEVER try to handle? (legal, medical, sensitive)
- Do you want the agent to book appointments? Take payments? Just take messages?

**Minutes 15-25: Personality Design**

Reference the personality framework:

> The agent's personality has 5 dials. Let me know where you want each one.

| Dial | Left End | Right End | Where? |
|------|----------|-----------|--------|
| Warmth | Professional/formal | Friendly/casual | _____ |
| Energy | Calm and steady | Upbeat and enthusiastic | _____ |
| Humor | Serious, no jokes | Light humor when natural | _____ |
| Assertiveness | Gentle, accommodating | Direct, confident | _____ |
| Verbosity | Short and efficient | Detailed and thorough | _____ |

- What's an example of how someone on your team would answer the phone?
- Any specific phrases, slang, or industry terms the agent should use?
- Any phrases that would feel wrong coming from your brand?

**Minutes 25-30: Logistics**
- Confirm area code preference for the number
- Confirm escalation path (how to reach the client when something's urgent)
- Set expectations: "I'll have a working version for you to test in [X] hours. You'll call it, give me feedback, and we'll tweak it."

---

## Phase 3: Build (Your Workflow)

### Starter Tier (2-4 hours)

1. **Buy Twilio number** in client's preferred area code
   ```
   Twilio Console -> Buy a Number -> Select area code -> Purchase
   Cost: $1.15/mo -- billed to your Twilio, passed through to client
   ```

2. **Create Vapi assistant**
   - Go to Vapi dashboard -> Assistants -> Create
   - Model: Claude (latest) via Anthropic
   - Voice: Let client choose from options (default: 11labs Josh or Alloy)
   - Write system prompt based on client questionnaire:
     - Agent name (or use a generic like "the front desk")
     - Business name and what they do
     - Services list
     - FAQ answers
     - Escalation instructions
     - Tone/personality settings
     - THE #1 RULE: Keep responses SHORT

3. **Import Twilio number into Vapi**
   - Vapi dashboard -> Phone Numbers -> Import from Twilio
   - Enter Account SID + Auth Token
   - Select the number -> Assign to the new assistant

4. **Configure SMS**
   - Twilio Console -> Messaging -> Services -> Create service
   - Add the number to the messaging service
   - Set webhook URL to Vapi's SMS endpoint
   - Test inbound + outbound SMS

5. **Test the agent**
   - Call the number from your phone -- run through 5 common scenarios
   - Text the number -- verify responses
   - Check: Does it stay in character? Is it too long? Does it handle "I want to speak to a human" correctly?

6. **Send test to client**

---

### Pro Tier (4-6 hours)

Everything in Starter, plus:

7. **Build custom personality from intake notes**
   - Apply personality dials from the intake call
   - Add industry-specific language
   - Build scenario handlers (if caller asks about X, do Y)
   - Write 3-5 example conversations for the system prompt as "golden examples"

8. **Configure call routing logic**
   - Urgent keywords -> text client immediately
   - Appointment requests -> specific response flow
   - Pricing questions -> answer or deflect per client preference

9. **Voice fine-tuning**
   - Adjust voice speed, stability, and similarity boost in Vapi
   - Test different voices with client if they want options

---

### Enterprise Tier (1-3 business days)

Everything in Pro, plus:

10. **Multi-number setup**
    - Buy additional Twilio numbers
    - Create separate Vapi assistants for each (or same assistant, different routing)
    - Each number can have its own personality if needed

11. **Fallback routing**
    - Configure AgentPhone as backup provider
    - Set up conditional forwarding: if Vapi fails -> route to AgentPhone
    - Test failover scenario

12. **Webhook integrations**
    - Identify client's systems (CRM, Slack, email, etc.)
    - Build webhook endpoints for call summaries
    - Test end-to-end: call comes in -> summary lands in their Slack/CRM
    - Document the webhook payload format for client's reference

---

## Phase 4: Client Testing

### Testing Session (All Tiers)

Schedule a 15-minute call with the client after setup is complete.

**The script:**

> "Alright, your agent is live on [number]. Here's what I want you to do right now -- call that number from your personal phone. Pretend you're a customer. Ask the questions your customers actually ask. I'll be on this line listening and taking notes."

Let them call. Watch for:
- [ ] Does the agent pick up within 2 rings?
- [ ] Does the greeting sound right?
- [ ] Does it answer their FAQ correctly?
- [ ] Is the tone matching what they asked for?
- [ ] Does it handle "can I speak to someone" correctly?
- [ ] Does it stay SHORT?

**After the test call:**

> "What'd you think? Anything that felt off? Anything you'd want it to say differently?"

Take notes. Make revisions live if they're small. Schedule a revision round if they're bigger.

### Revision Process

| Tier | Revisions Included | How It Works |
|------|-------------------|--------------|
| Starter | 1 round | Client lists changes -> you update within 24 hours |
| Pro | 3 rounds | Same process, more iterations |
| Enterprise | Unlimited for first 7 days, then monthly tune-ups |

A "revision round" = the client sends a list of changes, you implement them all at once. Not back-and-forth text conversations about individual words.

---

## Phase 5: Handoff

### What the Client Receives

**Send this in a clean email or document after final approval.**

---

**Your AI Agent -- Setup Complete**

Here's everything for your records:

**Your Agent**
- Phone number: [number]
- Agent name: [name or "your front desk AI"]
- Voice: [voice name]
- Live since: [date]

**How It Works**
- Calls to [number] are answered by your AI agent 24/7
- Texts to [number] get AI responses
- When something's urgent, you'll get a text at [client's number] with the details
- Call summaries are sent to [email/Slack/CRM -- if applicable]

**Monthly Costs (Paid Directly)**
- Phone number: ~$1.15/mo (Twilio)
- Voice calls: ~$0.05/min (Vapi -- only when agent is on a call)
- SMS: ~$0.0079/msg (Twilio)
- AI processing: ~$0.003/1K tokens (Claude API)
- Estimated total for [X] calls/month: ~$[Y]/mo

**Your Dashboard Access**
- Vapi dashboard: [URL] -- view call logs, transcripts, agent settings
- Twilio console: [URL] -- view SMS logs, phone number management
- Login credentials sent separately via secure link

**Support**
- Text YOUR_NAME at [number] for any issues
- Response time: same-day during business hours
- Support period: [14 or 30 days based on tier]
- After support period: monthly tune-up available for $197/mo

**Revision Rounds Remaining:** [X]

---

### Client Billing Setup

For ongoing costs, two options:

**Option A: Client owns the accounts (recommended for Pro/Enterprise)**
- Help client create their own Vapi + Twilio accounts
- Transfer the number and assistant to their accounts
- They pay providers directly -- you have no recurring involvement unless on a tune-up plan

**Option B: You manage the accounts (simpler for Starter)**
- Number and agent live on your Vapi/Twilio accounts
- You invoice the client monthly for actual usage + $0 markup
- Client can request transfer to their own accounts at any time

---

## Phase 6: Post-Setup

### Week 1 Check-In

Text the client 3 days after handoff:

> "Hey [name] -- how's the agent doing? Had any callers go through it yet? Anything you want tweaked?"

### Week 2 Check-In

Text at day 10:

> "Quick check-in -- your agent's been live for 10 days. Everything running smooth? Your [revision/support] window closes on [date] so let me know if you want to adjust anything."

### After Support Period Ends

> "Your [14/30]-day support period wrapped up. Everything's running on its own now. If you ever want me to review your call logs and tune the personality, that's $197/month -- just text me. Otherwise, you're all set."

### Monthly Tune-Up Process (Enterprise + Add-On Clients)

Each month:
1. Pull call logs from Vapi dashboard
2. Identify: calls where the agent struggled, common new questions, caller drop-offs
3. Update the system prompt to handle new scenarios
4. Test the changes
5. Send client a quick summary: "Updated your agent to handle [X] and [Y]. Tested and live."

---

## Onboarding Checklist (Master)

Copy this for every new client.

```
Client: _______________
Tier: Starter / Pro / Enterprise
Date paid: _______________

PRE-KICKOFF
[ ] Payment received
[ ] Pre-call questionnaire sent
[ ] Questionnaire received back
[ ] Website + reviews reviewed
[ ] Personality outline drafted

INTAKE (Pro/Enterprise only)
[ ] Intake call scheduled
[ ] Intake call completed
[ ] Personality dials documented
[ ] Scenario handlers documented

BUILD
[ ] Twilio number purchased: _______________
[ ] Vapi assistant created: _______________
[ ] Voice selected and configured
[ ] System prompt written
[ ] SMS configured
[ ] Call routing logic set (Pro+)
[ ] Webhook integrations built (Enterprise)
[ ] Fallback routing configured (Enterprise)
[ ] Internal testing complete (5+ test calls)

CLIENT TESTING
[ ] Testing session scheduled
[ ] Client tested the agent live
[ ] Feedback collected
[ ] Revision round 1 complete
[ ] Revision round 2 complete (Pro+)
[ ] Revision round 3 complete (Pro+)
[ ] Client approved final version

HANDOFF
[ ] Handoff document sent
[ ] Dashboard access provided
[ ] Billing setup confirmed (Option A or B)
[ ] Support channel confirmed

POST-SETUP
[ ] Day 3 check-in sent
[ ] Day 10 check-in sent
[ ] Support period end notice sent
[ ] Monthly tune-up scheduled (if applicable)
```
