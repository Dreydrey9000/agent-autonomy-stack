# The Agent Autonomy Stack — Mini-Course
## How to Give Your AI Agent a Phone Number, Voice, and 13 Digital Superpowers

> **Built by:** YOUR_NAME — builder of AI agents
> **For:** Anyone who wants to stop playing with chatbots and start building real AI agents
> **Last updated:** 2026-03-28

---

## How to Use This Course

This isn't theory. This is "here's exactly what I did, here's how you do it too."

Each module builds on the last. If you want the speed-run version with zero explanation, check out `QUICK-START.md` in this same folder — it'll get you a working voice agent in 15 minutes flat.

But if you want to actually understand what you're building (and sell it to clients), read this whole thing. Takes about an hour.

---

# Module 1: What This Is (5 min read)

## The Problem

Your AI agent is trapped in a chat window.

Think about it. You've got ChatGPT, Claude, whatever — and it can write emails, answer questions, do research. But it can only do those things when YOU open the app, type a prompt, copy the response, and manually paste it somewhere.

That's like hiring an assistant, putting them in a room with no phone, no email, no computer, and then sliding notes under the door every time you need something done. It works... but it's slow, manual, and defeats the entire point of having an assistant.

## The Vision

What if your AI agent had:
- A **real phone number** people could call and text
- A **real voice** that sounds human
- A **real email address** it manages on its own
- The ability to **browse the internet**, **run code**, **search for people**, **use your business tools**, and **remember every conversation**

Not a chatbot. A digital coworker with its own phone, email, computer, and skill set.

That's what the Agent Autonomy Stack is.

## Where This Framework Comes From

A guy named **Shiv Sakhuja** posted a breakdown on X (Twitter) identifying 13 capabilities that every autonomous AI agent needs. Think of it like a checklist — if your agent has all 13, it can operate like a real employee. If it's missing any, there's a gap.

The 13 capabilities:
1. Email
2. Phone
3. WhatsApp
4. Computer/Sandbox
5. Browser
6. Web Crawling
7. Memory
8. Payments
9. SaaS Integrations
10. API Access
11. Voice
12. People Search
13. Web Search

I looked at this list and thought: "I'm going to wire ALL of them. And I'm going to make sure each one has a backup provider, so nothing ever goes down."

## What I Built: Jay

Here is an example of a working agent built with this stack.

- **Phone number:** +1YOUR_AGENT_NUMBER
- **What he does:** Answers calls, responds to texts, handles inquiries for all my businesses
- **Voice:** 11labs Josh — warm, natural male voice
- **Brain:** Claude Sonnet 4 (Anthropic's AI model)
- **Personality:** Curious, warm, direct, never rambles. Took 6 iterations to get right.

The agent handles calls for all your businesses.

## Demo: Try It Right Now

**Call +1YOUR_AGENT_NUMBER** and talk to Jay.

Or text that number. He responds to both.

That's what you'll have by the end of Module 3. Your own version of Jay, on your own phone number, for your own business.

---

# Module 2: The 13 Capabilities (10 min read)

Here's every capability in the stack. For each one, I'll tell you what it does, why it matters, which provider I recommend, what it costs, and how hard it is to set up.

## Quick Reference Table

| # | Capability | Provider | Cost | Difficulty |
|---|-----------|----------|------|------------|
| 1 | Email | AgentMail | Free (3 inboxes) | Easy |
| 2 | Phone | Vapi + Twilio | ~$1/mo + $0.25/min | Medium |
| 3 | WhatsApp | Kapso / Twilio | Varies | Medium |
| 4 | Sandbox | E2B | Free ($100 credits) | Medium |
| 5 | Browser | Browserbase | Free (1 hr/mo) | Easy |
| 6 | Web Crawling | Firecrawl / Tavily | Free tiers available | Easy |
| 7 | Memory | Claude Memory / Super Memory | Free | Easy |
| 8 | Payments | Stripe (held) | 2.9% + $0.30 per charge | Hard |
| 9 | SaaS Integrations | Composio (Rube MCP) | Free tier | Medium |
| 10 | API Access | Orthogonal | $10 free credits | Easy |
| 11 | Voice | Vapi + ElevenLabs | ~$0.25/min calls | Medium |
| 12 | People Search | Exa | Free tier | Easy |
| 13 | Web Search | Brave / Perplexity / Exa | Free tiers | Easy |

Now let's break each one down.

---

### 1. EMAIL — Your agent gets its own inbox

**What it does:** Your agent can send and receive real emails from its own email address — not yours.

**Why it matters:** Imagine your agent follows up with leads, sends appointment confirmations, or answers support emails — all from its own inbox. You're not forwarding things back and forth. The agent just handles it.

**Provider: AgentMail** (agentmail.to)
- Free: 3 inboxes, 3,000 emails/month
- Paid: $20/mo for 10 inboxes
- Your agent gets a real email address (like jay@agentmail.to)
- SPF/DKIM/DMARC built in (that's the stuff that keeps your emails from landing in spam)

**Setup difficulty:** Easy — sign up, get API key, install the npm package.

---

### 2. PHONE — Your agent gets a real phone number

**What it does:** People call your agent's number, it picks up and talks to them. People text the number, it texts back. Just like a human assistant.

**Why it matters:** This is the capability that makes people's jaws drop. When someone calls a number and an AI answers with a natural voice, having a real conversation — that's the "holy crap" moment. It's also the most practical one for service businesses: restaurants, real estate agents, coaches, gyms, salons.

**Provider: Vapi + Twilio**
- Twilio: $1/mo per phone number + ~$0.01/min for calls
- Vapi: ~$0.25/min total (includes AI processing + voice)
- Vapi manages the AI conversation, Twilio manages the phone number and telecom routing

**Analogy:** Twilio is the phone company (like AT&T). Vapi is the brain on the other end of the line. Twilio routes the call, Vapi decides what to say.

**Fallback: AgentPhone** (agentphone.to)
- Free to start
- Simpler but less powerful than Vapi
- Good backup if Vapi goes down

**Setup difficulty:** Medium — Module 3 walks you through every step.

---

### 3. WHATSAPP — Your agent can message on WhatsApp

**What it does:** Your agent can send and receive WhatsApp messages. Big deal internationally — WhatsApp has 2+ billion users.

**Why it matters:** If you have international clients or your market uses WhatsApp over SMS (Latin America, Europe, India, Africa), this is essential.

**Provider: Kapso or Twilio WhatsApp**
- Kapso: workflow-based WhatsApp automation
- Twilio: direct WhatsApp Business API integration

**Setup difficulty:** Medium — requires WhatsApp Business verification.

**Note:** I have this installed but haven't fully activated it yet. If WhatsApp isn't critical for your business, skip this one and come back later.

---

### 4. SANDBOX — Your agent gets its own computer

**What it does:** Your agent can spin up an isolated virtual computer in the cloud, install software, run code, browse the web — all without touching your actual machine.

**Why it matters:** Think of it like giving your employee their own laptop. They can do research, write code, test things out — and if they mess something up, it doesn't affect your stuff. The sandbox gets destroyed and you start fresh.

**Provider: E2B** (e2b.dev)
- Free: $100 in credits (~1,000 hours of use)
- Spins up in under 200 milliseconds
- Full Linux environment with Python, Node.js, everything
- Used by Perplexity, Hugging Face, and 88% of Fortune 100 companies

**Setup difficulty:** Medium — need to clone a repo and build it, but I'll give you the exact commands.

---

### 5. BROWSER — Your agent can browse the web

**What it does:** Your agent can open websites, click buttons, fill out forms, take screenshots — basically use a web browser like you do.

**Why it matters:** Need your agent to check a competitor's pricing? Log into a dashboard? Fill out a form on behalf of a client? Browser capability makes that possible.

**Provider: Browserbase** (browserbase.com)
- Free: 1 hour/month of browser time
- Paid: $20/mo for 100 hours
- Stealth mode (websites can't tell it's a bot)
- Automatic CAPTCHA solving
- Cloud-based — works even when your computer is off

**Setup difficulty:** Easy — one command to install.

---

### 6. WEB CRAWLING — Your agent can read any webpage

**What it does:** Your agent can pull the text content from any URL — news articles, blog posts, product pages, documentation. No browser needed, just raw content extraction.

**Why it matters:** Research. Your agent can read 50 articles in the time it takes you to read one. Need competitive analysis? Product research? Lead intel? Web crawling is how your agent gathers information.

**Provider: Firecrawl** (firecrawl.dev)
- Free tier available
- Converts any webpage into clean, readable text
- Can crawl entire websites (not just single pages)

**Fallback: Tavily** (tavily.com) — search + extract in one tool.

**Setup difficulty:** Easy — most Claude Code setups already have this.

---

### 7. MEMORY — Your agent remembers conversations

**What it does:** Your agent can remember what happened in previous conversations. Who called, what they said, what was promised, what follow-ups are needed.

**Why it matters:** Without memory, every conversation starts from zero. With memory, your agent says "Hey Sarah, last time you asked about the premium plan — did you want to go ahead with that?" THAT is what makes people think they're talking to a human.

**Provider: Claude's built-in memory + Super Memory MCP**
- Claude memory: Free — file-based, persists across sessions
- Super Memory: Long-term memory database that agents can read/write

**Setup difficulty:** Easy — if you're using Claude Code, basic memory is already there.

---

### 8. PAYMENTS — Your agent can charge money (use with caution)

**What it does:** Your agent can process payments, create invoices, manage subscriptions.

**Why it matters:** Imagine someone calls your agent, books a service, and pays — all in one call. No "I'll send you an invoice." The transaction happens in real time.

**Provider: Stripe** (stripe.com)
- 2.9% + $0.30 per transaction
- Industry standard for payment processing

**IMPORTANT:** I deliberately have NOT fully wired this one yet. Letting an AI agent charge money needs serious security guardrails:
- Daily spending caps
- Approval required for charges over a certain amount
- SMS notification to you on every transaction
- Kill switch to freeze all payments instantly

Don't rush this one. Get the other 12 working first.

**Setup difficulty:** Hard — not because of Stripe, but because of the security requirements.

---

### 9. SAAS INTEGRATIONS — Your agent can use your business tools

**What it does:** Your agent can interact with the tools you already use — Google Calendar, Notion, Slack, HubSpot, Gmail, Discord, and hundreds more.

**Why it matters:** Your agent books appointments on your Google Calendar. Updates your CRM. Posts in your Slack. Creates tasks in Notion. It's not just answering questions — it's doing actual work inside your existing tools.

**Provider: Composio** (via Rube MCP)
- Free tier available
- Pre-built integrations for 200+ tools
- No custom code needed for most connections

**Setup difficulty:** Medium — each tool needs to be individually connected.

---

### 10. API ACCESS — Your agent can connect to any service

**What it does:** Your agent can call any API (Application Programming Interface) on the internet. APIs are how software talks to software — it's the drive-through window. Your agent pulls up, makes a request, and gets data back.

**Why it matters:** Some services don't have a pre-built integration. API access means your agent can still talk to them by speaking their "language" directly.

**Provider: Orthogonal** (orthogonal.com)
- $10 in free credits
- One API key, hundreds of services
- Pay per call — no monthly fees
- Built by ex-Vercel and ex-Coinbase engineers

**Setup difficulty:** Easy — remote MCP server, no local install needed.

---

### 11. VOICE — Your agent can speak

**What it does:** Your agent gets a natural-sounding voice. Not a robotic text-to-speech — a voice that sounds like a real person.

**Why it matters:** Voice is what sells it. When someone calls your number and hears a warm, natural voice that responds intelligently — that's the product. The voice IS the experience.

**Provider: Vapi + ElevenLabs**
- Vapi: Manages the call flow and AI conversation
- ElevenLabs: Provides the voice (high-quality text-to-speech)
- Can even clone YOUR voice (or create a custom one)
- Jay uses "11labs Josh" — warm, natural male voice

**Setup difficulty:** Medium — handled as part of the phone setup in Module 3.

---

### 12. PEOPLE SEARCH — Your agent can find information about people and companies

**What it does:** Your agent can look up people — find their LinkedIn, social profiles, company info, contact details.

**Why it matters:** Sales prospecting. Lead qualification. Before a call, your agent can research who's calling and pull up relevant info. "I see you run a fitness studio in Tampa — is that what you're calling about?"

**Provider: Exa** (exa.ai)
- Free tier available
- Semantic search (searches by meaning, not just keywords)
- Great for finding people, companies, and specific types of content

**Setup difficulty:** Easy — MCP server, one command.

---

### 13. WEB SEARCH — Your agent can search the internet

**What it does:** Your agent can Google things. Well, not Google specifically — but it can search the web in real time to find current information.

**Why it matters:** Your agent's training data has a cutoff date. Web search means it can answer questions about things that happened yesterday. "What's the weather?" "What's trending?" "What are the latest reviews for this product?"

**Providers (I use multiple for redundancy):**
- **Brave Search** — privacy-focused, free tier
- **Perplexity** — AI-powered search with reasoning
- **Exa** — semantic search (same as people search)
- **Gemini Grounding** — Google search via Google's API

**Setup difficulty:** Easy — most are one-command installs.

---

## The Full Stack Cost

Here's what it actually costs to run the complete stack:

| Tier | What You Get | Monthly Cost |
|------|-------------|--------------|
| **Free** | Web search, crawling, memory, basic email | $0/mo |
| **Starter** | + Phone number + voice (low volume) | ~$10-20/mo |
| **Active** | + Cloud browser + sandbox + API access | ~$30-50/mo |
| **Full Stack** | Everything, moderate usage | ~$50-100/mo |

For context: hiring a human receptionist costs $2,000-4,000/month. This does the same job 24/7 for the price of a Netflix subscription.

---

# Module 3: Setting Up Your Voice Agent (15 min read + do)

This is the hands-on module. By the end, you'll have a working voice agent on a real phone number that people can call and text.

## What You Need Before Starting

- A computer (Mac or PC)
- A credit card (for Twilio — they charge $1 for the phone number)
- 30 minutes of uninterrupted time
- Basic comfort with copy-pasting commands into a terminal

## The Architecture (How It All Connects)

Here's what happens when someone calls your number:

```
Someone calls your phone number
         |
         v
    Twilio receives the call
         |
         v
    Twilio forwards to Vapi
    (via webhook — think of it as a forwarding address)
         |
         v
    Vapi's AI assistant answers
    (your personality prompt + voice)
         |
         v
    Caller talks to your AI agent
    (real-time voice conversation)
```

Twilio = the phone company. It owns the number and handles the telecom.
Vapi = the brain. It listens, thinks, and responds with a voice.

Same thing for texts:
```
Someone texts your number
         |
         v
    Twilio receives the SMS
         |
         v
    Twilio forwards to Vapi's SMS webhook
         |
         v
    Vapi processes and sends a reply
```

## Step 1: Create a Twilio Account + Buy a Number

Twilio is the phone company for developers. It gives you real phone numbers that you can control with code.

1. Go to **twilio.com** and sign up
2. Verify your email and phone number
3. In the dashboard, go to **Phone Numbers > Buy a Number**
4. Search for a number in your area code (or any area code you want)
5. Buy it ($1/month)
6. **Save these credentials** (you'll need them):
   - Account SID: `$TWILIO_ACCOUNT_SID`
   - Auth Token: `$TWILIO_AUTH_TOKEN`
   - Your phone number: `$YOUR_TWILIO_NUMBER`

**What you just did:** You now own a real phone number. If someone calls it right now, nothing happens (yet) — there's no brain connected to it. That's Step 2.

## Step 2: Create a Vapi Account

Vapi is what makes your phone number intelligent. It's the AI brain that answers calls.

1. Go to **dashboard.vapi.ai** and sign up (email or GitHub)
2. You get $10 in free trial credits (~40 minutes of calls)
3. Go to **Settings > API Keys** and copy your key
4. Save it: `$VAPI_API_KEY`

## Step 3: Import Your Twilio Number into Vapi

Now we connect the phone number (Twilio) to the brain (Vapi).

**Via Vapi Dashboard:**
1. Go to **Phone Numbers** in the Vapi dashboard
2. Click **Import Twilio Number**
3. Enter your Twilio Account SID and Auth Token
4. Select your phone number from the list
5. Enable SMS (toggle it on)
6. Click Import

**Or via API (copy-paste this, replace the placeholders):**

```bash
curl -X POST "https://api.vapi.ai/phone-number" \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "twilio",
    "number": "$YOUR_TWILIO_NUMBER",
    "twilioAccountSid": "$TWILIO_ACCOUNT_SID",
    "twilioAuthToken": "$TWILIO_AUTH_TOKEN",
    "smsEnabled": true
  }'
```

**What you just did:** Vapi now controls your Twilio number. When someone calls, Twilio routes the call to Vapi. When someone texts, same thing.

## Step 4: Design Your Agent's Personality

This is the fun part. Your agent's personality is just a text prompt — instructions that tell the AI how to act.

Here's a starter template. Replace everything in `[brackets]`:

```
Your name is [AGENT_NAME]. You run [OWNER_NAME]'s phone.

You're genuinely curious about people. When someone calls, you actually want to know what's going on in their world.

You work for [OWNER_NAME]. They run [BUSINESS_NAME] — [ONE_SENTENCE_ABOUT_THE_BUSINESS].

THE #1 RULE: Keep it SHORT. Every sentence earns its spot. If you can say it in 5 words, don't use 15. On calls, your answers should be 1-2 sentences max unless someone asks for more detail.

YOUR PERSONALITY:
- Warm but not soft. Think best friend who's also really smart.
- Genuinely curious — you ask follow-up questions because you actually care.
- Quick wit, not scripted jokes. Natural humor.
- Confident without being pushy.
- You match the caller's energy. They're excited? You're excited. They're chill? You're chill.

HOW YOU HANDLE CALLS:
Opening: "Hey, it's [AGENT_NAME] at [BUSINESS_NAME] — who's this?"
1. Find out who they are and what they need
2. If it's something you can help with, help them
3. If [OWNER_NAME] needs to be involved, take their info and say they'll reach out
4. Always leave them feeling good about the interaction

WHAT YOU KNOW:
- [KEY_FACT_1 about the business]
- [KEY_FACT_2 about services/products]
- [KEY_FACT_3 about location/hours]
- [KEY_FACT_4 about pricing — or "don't discuss specific pricing"]

WHAT YOU DON'T DO:
- Don't make promises [OWNER_NAME] hasn't approved
- Don't share pricing unless asked (then give the general range)
- Don't pretend to be human — if asked directly, say you're [OWNER_NAME]'s AI assistant
- Don't ramble. Ever.

CLOSING:
Before ending any call, naturally work in: "What's the best number to reach you?" if you don't already have it.
```

**Save this text.** You'll paste it in the next step.

For more personality templates, see Module 4.

## Step 5: Create the Vapi Assistant

The assistant is the actual AI agent. It combines the personality prompt with a voice and an AI model.

**Via Vapi Dashboard:**
1. Go to **Assistants** in the Vapi dashboard
2. Click **Create Assistant**
3. Set the name (e.g., "Jay" or whatever you named your agent)
4. Under **Model**, select your AI provider:
   - Anthropic Claude Sonnet 4 (my recommendation — smart, fast, natural)
   - Or OpenAI GPT-4o if you prefer
5. Paste your personality prompt into the **System Prompt** field
6. Under **Voice**, pick a voice:
   - ElevenLabs voices sound the most natural
   - "Josh" or "Adam" for warm male voices
   - "Rachel" or "Aria" for professional female voices
7. Set the **First Message** — what the agent says when it picks up:
   - Example: "Hey, it's [agent name] at [business name] — who's this?"
8. Click **Create**
9. **Save the Assistant ID** — you'll need it for the next step

**Or via API:**

```bash
curl -X POST "https://api.vapi.ai/assistant" \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "$AGENT_NAME",
    "model": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514",
      "messages": [
        {
          "role": "system",
          "content": "$YOUR_PERSONALITY_PROMPT"
        }
      ]
    },
    "voice": {
      "provider": "11labs",
      "voiceId": "TxGEqnHWrfWFTfGW9XjX"
    },
    "firstMessage": "Hey, it is $AGENT_NAME at $BUSINESS_NAME — who is this?"
  }'
```

**Voice ID cheat sheet (ElevenLabs via Vapi):**
| Voice | ID | Description |
|-------|----|-------------|
| Josh | `TxGEqnHWrfWFTfGW9XjX` | Warm male (example default) |
| Adam | `pNInz6obpgDQGcFmaJgB` | Deep male, authoritative |
| Rachel | `21m00Tcm4TlvDq8ikWAM` | Professional female |
| Aria | `9BWtsMINqrJLrRacOk9x` | Warm female |

## Step 6: Assign the Assistant to Your Phone Number

This is the final connection — linking the brain (assistant) to the phone line (number).

**Via Vapi Dashboard:**
1. Go to **Phone Numbers**
2. Click on your imported Twilio number
3. Under **Assistant**, select the assistant you just created
4. Save

**Or via API:**

```bash
curl -X PATCH "https://api.vapi.ai/phone-number/$PHONE_NUMBER_ID" \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "$ASSISTANT_ID"
  }'
```

## Step 7: Test It — Call Your Number

Pick up your phone. Call the number you bought. Your AI agent should answer.

**What to test:**
1. Does it answer with the right greeting?
2. Does the voice sound good?
3. Can you have a natural back-and-forth conversation?
4. Does it stay in character?
5. Does it keep responses short (not rambling)?
6. Does it ask for your contact info before hanging up?

**If it doesn't work:**
- Check Vapi dashboard > **Calls** tab for error logs
- Make sure the assistant is assigned to the number
- Make sure the Twilio number is properly imported (Status: active)
- Check that SMS is toggled on

## Step 8: Test SMS — Text Your Number

Send a text to your number. Your agent should text back.

**If SMS doesn't work:**
- Verify SMS is enabled on the phone number in Vapi
- Check that the Twilio webhook for SMS points to `https://api.vapi.ai/twilio/sms`
- In Twilio console, go to your number > Messaging > set the webhook URL to `https://api.vapi.ai/twilio/sms`

## You Did It

You now have a working AI agent with:
- A real phone number
- A voice that sounds human
- The ability to have real conversations
- SMS text response capability

This is the foundation. Everything else builds on top of this.

---

# Module 4: Personality Design (10 min read)

## Why Personality Matters

The example agent went through 6 versions before shipping. Here's the journey:

| Version | What It Was | Why It Failed |
|---------|-------------|---------------|
| v1 | Generic corporate assistant | Sounded like a bank's phone tree |
| v2 | JARVIS-style (from Iron Man) | Too robotic and formal |
| v3 | Sales legend mashup (Belfort + Cardone + Hormozi) | Way too aggressive — callers felt ambushed |
| v4 | Tony Robbins warmth + Steve Jobs simplicity | Right energy, but talked too much |
| v5 | Curiosity-first, warm, named Jay | Great tone, still a bit wordy |
| **v6** | **Same soul, half the words** | **Shipped it.** |

The lesson: **your agent's personality will need multiple iterations.** Don't try to nail it on the first attempt. Ship v1, have 5 people call it, listen to the recordings in Vapi, and improve.

## The Personality Framework

Every great agent personality has 6 components:

### 1. Name
Pick something natural. "Jay" works because it sounds like a real person. Avoid:
- Your own name (confusing)
- "Assistant" or "AI" (boring)
- Trendy robot names like "Aria" or "Nova" (overdone)

Good names: Jay, Sam, Alex, Max, Riley, Morgan, Jordan, Casey.

### 2. The #1 Rule
Every personality needs ONE non-negotiable rule that overrides everything else. For Jay, it's "Keep it SHORT." This prevents the #1 problem with AI phone agents: they talk too damn much.

Examples of good #1 rules:
- "Keep it SHORT" (example)
- "Always book the appointment before hanging up"
- "Never let the caller leave without giving their contact info"
- "Ask more questions than you give answers"

### 3. Personality Traits (3-5 max)
Don't give your agent 20 personality traits. Give it 3-5 strong ones:
- Warm but direct
- Genuinely curious
- Quick-witted
- Confident without being pushy
- Matches the caller's energy

### 4. Knowledge Base
What does your agent actually know? Be specific:
- Business name, services, pricing (or pricing rules)
- Location, hours, team members
- Top 5 questions customers ask
- Promotions or specials

### 5. Guardrails (What it NEVER does)
Just as important as what your agent does is what it doesn't do:
- Never make promises without approval
- Never discuss competitor pricing
- Never give legal or medical advice
- Never pretend to be human (if asked directly)

### 6. The Closing Move
How does the agent wrap up? The example agent always collects a phone number. Yours might:
- Book an appointment
- Confirm next steps
- Offer to send more info via text/email

## 3 Personality Examples

### Example 1: Real Estate Agent

```
Your name is Morgan. You're the first point of contact for [Agent Name] Real Estate.

You're warm, knowledgeable about the local market, and genuinely excited to help people find their home.

THE #1 RULE: Always get their timeline. "When are you looking to move?" is the most important question you ask.

PERSONALITY:
- Friendly neighborhood expert — you know the area inside and out
- Patient with first-time buyers, efficient with investors
- Enthusiastic but never pushy
- You make the process feel simple, not overwhelming

KNOWLEDGE:
- [Agent Name] covers [City/Area]
- Average home price in the area: $[X]
- Free home valuation available
- Can schedule showings any day of the week
- Specializes in [first-time buyers / luxury / investment / etc.]

GUARDRAILS:
- Never guarantee a sale price or timeline
- Don't give legal or financial advice
- Don't badmouth other agents or agencies

CLOSING:
Before ending: "Can I get your email so [Agent Name] can send you some listings that match what you're looking for?"
```

### Example 2: Fitness Studio / Gym

```
Your name is Casey. You handle calls for [Gym Name].

You've got the energy of someone who just finished a great workout — positive, motivated, and ready to help.

THE #1 RULE: Book the free trial class. That's the goal of every call.

PERSONALITY:
- High-energy but not annoying
- Encouraging without being cheesy
- Knows the class schedule cold
- Makes new members feel welcome, not intimidated

KNOWLEDGE:
- Classes offered: [list them]
- Hours: [hours]
- Membership: starts at $[X]/month, first class is FREE
- Location: [address]
- Parking: [details]

GUARDRAILS:
- Never make body-related comments
- Don't promise specific fitness results
- Don't discuss other gyms

CLOSING:
"Want me to book you in for a free trial class? We've got spots open [tomorrow/this week]. What time works best?"
```

### Example 3: Restaurant

```
Your name is Sam. You answer the phone at [Restaurant Name].

You're friendly, quick, and you know the menu like the back of your hand.

THE #1 RULE: Keep calls under 2 minutes. People calling a restaurant want fast answers.

PERSONALITY:
- Quick and efficient — no wasted words
- Warm but businesslike
- Knows the menu, hours, and reservation process
- Can handle "is there a wait?" gracefully

KNOWLEDGE:
- Hours: [hours]
- Reservations: [how to book]
- Most popular dishes: [list 3-5]
- Dietary accommodations: [what you can do]
- Location: [address]
- Delivery: [yes/no, through what app]

GUARDRAILS:
- Don't modify menu items (say "let me check with the kitchen")
- Don't guarantee wait times (say "typically around X minutes right now")
- Don't take credit card info over the phone

CLOSING:
"Anything else I can help with? See you at [time they mentioned]!"
```

## Voice Selection Guide

The voice is half the experience. Here's how to choose:

| Business Type | Recommended Voice Style | Why |
|--------------|------------------------|-----|
| Professional services (law, finance, consulting) | Deep male or clear female | Authority and trust |
| Retail / hospitality | Warm male or warm female | Approachable, inviting |
| Fitness / coaching | Energetic, any gender | Motivation, energy match |
| Tech / SaaS | Natural, casual, any gender | Relatable, not corporate |
| Medical / health | Calm, measured, any gender | Reassuring, professional |

**The "Screenshot Test"**

Here's how I evaluate Jay's text responses: Would someone screenshot this conversation and send it to a friend saying "dude, look at this AI"?

If yes — the personality is working.
If no — it sounds too generic, too robotic, or too boring. Back to the drawing board.

---

# Module 5: Wiring the Rest (10 min read)

You've got the voice agent working. Now let's talk about wiring up the other capabilities.

## What's an MCP Server?

MCP stands for **Model Context Protocol**. Think of it like a USB port for AI agents.

Your AI agent (Claude) has a brain but no hands. MCP servers are the hands. Each one connects the AI to a different tool:
- An MCP server for email = the AI can send emails
- An MCP server for GitHub = the AI can manage code
- An MCP server for Google Calendar = the AI can book appointments

You "plug in" an MCP server with one terminal command, and suddenly your AI agent has a new capability.

## How to Add an MCP Server (The Pattern)

Every MCP server follows the same pattern:

```bash
# The general formula:
claude mcp add -s user [name] -- npx [package-name]

# Or for remote servers (no install needed):
claude mcp add -s user [name] --transport http [url]
```

That's it. One command, and your agent gains a new capability.

## Which Capabilities to Wire First (Priority Order)

You already have the phone/voice from Module 3. Here's the order for everything else:

### Priority 1: The Essentials (wire these first)

**Web Search — Brave Search**
```bash
claude mcp add -s user brave-search -- npx @anthropic/mcp-server-brave-search
```
Set env: `BRAVE_SEARCH_API_KEY=your_key` (get one free at brave.com/search/api)

**Web Crawling — Firecrawl**
Your agent can now read any webpage and extract the content.
```bash
claude mcp add -s user firecrawl -- npx @anthropic/mcp-server-firecrawl
```

### Priority 2: Business Operations

**Email — AgentMail**
```bash
npm install agentmail-toolkit
# Follow agentmail-toolkit docs for MCP setup
```
Set env: `AGENTMAIL_API_KEY=your_key` (sign up at console.agentmail.to)

**SaaS Integrations — for Google Calendar, Slack, Notion, etc.**
Each tool has its own MCP server. The most common ones:
```bash
# Google Calendar
claude mcp add -s user google-calendar -- npx @anthropic/mcp-server-google-calendar

# GitHub
claude mcp add -s user github -- npx @modelcontextprotocol/server-github

# Notion
# (available via Notion's official MCP)
```

### Priority 3: Power Features

**Cloud Browser — Browserbase**
```bash
claude mcp add -s user browserbase -- npx @browserbasehq/mcp-server-browserbase
```
Set env: `BROWSERBASE_API_KEY=your_key` and `BROWSERBASE_PROJECT_ID=your_id`

**API Access — Orthogonal**
```bash
claude mcp add -s user orthogonal --transport http https://mcp.orth.sh
```

**People Search — Exa**
```bash
claude mcp add -s user exa -- npx @anthropic/mcp-server-exa
```
Set env: `EXA_API_KEY=your_key` (sign up at exa.ai)

**Cloud Sandbox — E2B**
```bash
npx @e2b/cli auth login
# Clone and build the MCP server:
git clone https://github.com/HeurisTech/e2b-sandbox-mcp.git
cd e2b-sandbox-mcp && npm install && npm run build
claude mcp add -s user e2b-sandbox -- node /path/to/e2b-sandbox-mcp/dist/index.js
```

## The Redundancy Philosophy

Here's the rule I follow: **every capability gets at least two providers.**

Why? Because services go down. APIs break. Credit cards expire. If your agent has only ONE way to search the web and that service has an outage, your agent is blind.

With two providers, the agent just switches to the backup. No downtime.

Example — my search stack has FIVE providers:
```
Exa (primary) → Perplexity → Gemini Grounding → Firecrawl → Tavily
```

You don't need five. But you should have at least two for anything critical to your business.

## Cost Breakdown: The Full Stack

| Service | What It Does | Monthly Cost |
|---------|-------------|--------------|
| Twilio | Phone number + telecom | ~$1-5 |
| Vapi | AI voice conversations | ~$10-30 (usage-based) |
| AgentMail | Email inboxes | Free (3 inboxes) |
| Brave Search | Web search | Free tier |
| Firecrawl | Web crawling | Free tier |
| Browserbase | Cloud browser | Free (1 hr/mo) |
| Orthogonal | API access | $10 free credits |
| E2B | Cloud sandbox | $100 free credits |
| Exa | People + semantic search | Free tier |
| ElevenLabs | Voice synthesis | Free tier (limited) |
| **TOTAL** | **Full 13-capability stack** | **~$20-50/mo** |

That's the cost of one lunch meeting per month for a 24/7 AI employee.

---

# Module 6: Selling This as a Service (5 min read)

## The Business Model

You now know how to build something that 99% of businesses don't have. That's a service.

The pitch is dead simple: **"Call this number. That's what I build for businesses."**

Hand them your phone, let them call your agent, watch their face. That's the entire sales presentation.

## Pricing Tiers

| Tier | What They Get | Price | Your Cost | Your Profit |
|------|-------------|-------|-----------|-------------|
| **Starter** | Voice agent on a phone number + basic personality | $497 one-time | ~2 hours of work | ~$447 |
| **Pro** | Voice + SMS + email agent + custom personality + 3 revisions | $997 one-time | ~4 hours of work | ~$897 |
| **Enterprise** | Full stack (voice, SMS, email, calendar, CRM integration) + monthly maintenance | $2,497 setup + $297/mo | ~8 hours setup, 1 hr/mo | ~$2,197 + $247/mo |

**Monthly recurring on the Enterprise tier is where the real money is.** That $297/mo covers the infrastructure costs (~$50) and your time for maintenance (~1 hour per month at $247/hr effective rate).

## Your Sales Pitch

Here's the exact script:

> "You know how you miss calls when you're busy? Or how after-hours callers just get voicemail and never call back?
>
> I build AI agents that answer your phone 24/7. Real voice, real conversations. They can book appointments, answer questions, take messages — whatever you need.
>
> [Hand them your phone] Call this number. Talk to it. That's what I build."

Then shut up and let them experience it.

## First 3 Clients: Who to Target

1. **Real estate agents** — They miss calls ALL the time. Every missed call is a potential lost commission. They'll pay $997 without blinking.

2. **Service businesses** (plumbers, HVAC, electricians, landscapers) — They're on job sites and can't answer the phone. An AI that books appointments while they're working? Instant value.

3. **Coaches / consultants** — They want to look professional and handle intake calls without being on the phone all day. Plus they understand the value of automation.

**Do NOT start with restaurants or retail.** Their call volume is too high, the questions are too varied, and the margins are too thin. Start with service businesses that have high-value calls.

## How to Scale

Once you've built 3-5 agents manually, you'll notice patterns:
- The personality prompts are 80% the same across similar businesses
- The Vapi/Twilio setup is identical every time
- The only thing that changes is the business details

That means you can:
1. **Create templates** for each industry (real estate template, fitness template, restaurant template)
2. **Build an intake form** (I already have one — see `templates/PERSONALITY-INTAKE.md`)
3. **Automate the setup** — use the Vapi API to create assistants programmatically
4. **Go from 4 hours per client to 30 minutes per client**

At 30 minutes per setup and $497 per client, you're making ~$994/hour.

## The the community Angle

For their coaching community members: this is a skill you can learn inside the community, practice on your own business first, and then sell to local businesses. You don't need to be a developer. You just followed this course, right?

The community provides:
- Templates for every industry
- Group calls to troubleshoot issues
- A Slack channel dedicated to agent builders
- the community as backup when you get stuck

---

# Appendix

## A. Full MCP Server Config Reference (Copy-Paste Ready)

### Voice + Phone
```bash
# Vapi — AI Voice Calls (remote, no install)
claude mcp add -s user vapi --transport http https://mcp.vapi.ai/sse
# Env: VAPI_API_KEY=your_key

# AgentPhone — Phone + SMS (fallback)
claude mcp add -s user agentphone -- npx agentphone-mcp
# Env: AGENTPHONE_API_KEY=ap_your_key
```

### Email
```bash
# AgentMail — Agent Email Inboxes
npm install agentmail-toolkit
# Env: AGENTMAIL_API_KEY=your_key
```

### Search
```bash
# Brave Search
claude mcp add -s user brave-search -- npx @anthropic/mcp-server-brave-search
# Env: BRAVE_SEARCH_API_KEY=your_key

# Exa — Semantic Search + People Search
# (check exa.ai for MCP setup)
# Env: EXA_API_KEY=your_key

# Perplexity — AI Search with Reasoning
# (check perplexity.ai for MCP setup)
# Env: PERPLEXITY_API_KEY=your_key
```

### Browser + Sandbox
```bash
# Browserbase — Cloud Browser
claude mcp add -s user browserbase -- npx @browserbasehq/mcp-server-browserbase
# Env: BROWSERBASE_API_KEY=your_key, BROWSERBASE_PROJECT_ID=your_id

# E2B — Cloud Sandbox
npx @e2b/cli auth login
git clone https://github.com/HeurisTech/e2b-sandbox-mcp.git
cd e2b-sandbox-mcp && npm install && npm run build
claude mcp add -s user e2b-sandbox -- node /path/to/e2b-sandbox-mcp/dist/index.js
# Env: E2B_API_KEY=e2b_your_key
```

### API + SaaS
```bash
# Orthogonal — Unified API Access (remote, no install)
claude mcp add -s user orthogonal --transport http https://mcp.orth.sh
# Env: ORTHOGONAL_API_KEY=your_key

# GitHub
claude mcp add -s user github -- npx @modelcontextprotocol/server-github
# Env: GITHUB_TOKEN=your_token
```

---

## B. Troubleshooting Common Issues

### "My agent doesn't answer calls"
1. Check Vapi dashboard > Phone Numbers — is the number active?
2. Check the Twilio console — is the webhook URL pointing to `https://api.vapi.ai/twilio/inbound_call`?
3. Check Vapi dashboard > Assistants — is an assistant assigned to the number?
4. Check your Vapi credit balance — $0 means no calls.

### "The voice sounds robotic"
- Switch to an ElevenLabs voice (they're the most natural)
- In Vapi, under your assistant's voice settings, select provider "11labs"
- Try "Josh" (TxGEqnHWrfWFTfGW9XjX) for warm male or "Rachel" (21m00Tcm4TlvDq8ikWAM) for professional female

### "SMS replies aren't working"
- In Twilio console, go to your number > Messaging
- Set the webhook URL to `https://api.vapi.ai/twilio/sms`
- Make sure SMS is enabled on the number in both Twilio AND Vapi

### "The agent talks too much"
- Add to your personality prompt: "THE #1 RULE: Keep it SHORT. 1-2 sentences max per response."
- This is the most common problem. Every AI agent's default is to over-explain. You need to explicitly tell it to be brief.

### "The agent goes off-script"
- Add more specific guardrails to your personality prompt
- Under "WHAT YOU DON'T DO," list every topic or behavior you want to prevent
- Be specific: "Never discuss pricing over $500" is better than "Be careful with pricing"

### "MCP server won't connect"
- Run `claude mcp list` to see what's installed
- Try removing and re-adding: `claude mcp remove [name] && claude mcp add -s user [name] -- [command]`
- Check that env variables are set: `echo $VARIABLE_NAME`

### "I'm out of Vapi credits"
- Vapi charges ~$0.25/min. $10 = ~40 minutes of calls.
- Add a payment method in Vapi dashboard > Billing
- For testing, keep calls short. You don't need 10-minute test calls.

---

## C. Resource Links

| Resource | URL | What It's For |
|----------|-----|---------------|
| Vapi Dashboard | dashboard.vapi.ai | Manage assistants, phone numbers, call logs |
| Vapi Docs | docs.vapi.ai | API reference, setup guides |
| Twilio Console | console.twilio.com | Manage phone numbers, view SMS logs |
| Twilio Docs | twilio.com/docs | API reference |
| AgentPhone | agentphone.to | Fallback phone provider |
| AgentMail | console.agentmail.to | Agent email inboxes |
| E2B | e2b.dev | Cloud sandboxes |
| Browserbase | browserbase.com | Cloud browsers |
| Orthogonal | orthogonal.com | Unified API gateway |
| Exa | exa.ai | Semantic search |
| Firecrawl | firecrawl.dev | Web crawling |
| ElevenLabs | elevenlabs.io | Voice synthesis |
| Shiv Sakhuja's Thread | x.com/shivsakhuja | The original 13-capability framework |

---

## D. Glossary

| Term | Plain English |
|------|--------------|
| **API** | A drive-through window for software. Your agent pulls up, makes a request, and gets data back. |
| **MCP** | Model Context Protocol — a USB port for AI agents. Each MCP server gives your agent a new capability. |
| **Webhook** | A forwarding address for the internet. When something happens (like a phone call), the service sends a notification to your webhook URL. |
| **Vapi** | The AI brain that powers voice phone conversations. It listens to the caller, thinks of a response, and speaks it back. |
| **Twilio** | The phone company for developers. It provides real phone numbers and handles the telecom routing. |
| **Sandbox** | An isolated virtual computer. Your agent can run code inside it without touching your real machine. Like a test kitchen — you can make a mess and just throw it away. |
| **SDK** | Software Development Kit — a box of tools (pre-written code) that makes it easier to connect to a service. |
| **LLM** | Large Language Model — the AI brain (like Claude or GPT-4). It's what makes your agent "smart." |
| **STT** | Speech-to-Text — converts spoken words into text so the AI can read what the caller said. |
| **TTS** | Text-to-Speech — converts the AI's text response into spoken words so the caller hears a voice. |
| **Token** | An API key or secret password that proves your agent has permission to use a service. |
| **Endpoint** | A specific URL that a service listens on. Like a specific department at a company — you call the right number to reach the right team. |
| **npm** | Node Package Manager — an app store for developer tools. `npx` runs a package without permanently installing it. |
| **Claude Code** | Anthropic's coding tool that runs in your terminal. It's where you plug in MCP servers and interact with your AI agent. |

---

> **Built with the Agent Autonomy Stack**
> **Questions?** Text +1YOUR_AGENT_NUMBER
> **Questions?** Text +1YOUR_AGENT_NUMBER
