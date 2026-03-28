---
name: agent-setup
description: Set up a Vapi + Twilio AI phone agent with custom personality in one session. Voice + SMS on the same number.
---

# AI Phone Agent Setup

Set up a fully working AI phone agent powered by Vapi + Twilio. By the end of this skill, you will have an AI that answers phone calls with a custom personality AND handles SMS — all on one phone number.

**What you need before starting:**
- A Vapi account (https://vapi.ai) with an API key
- A Twilio account (https://twilio.com) with Account SID + Auth Token
- An Anthropic API key added to your Vapi dashboard (for Claude as the brain)

**What you get when done:**
- A phone number that an AI answers with your custom personality
- SMS capability on the same number
- A system prompt tuned to your business/use case

---

## How this works (the big picture)

```
Caller dials your number
       |
   Twilio receives the call
       |
   Vapi intercepts it (Twilio forwards to Vapi)
       |
   Vapi sends audio to Deepgram (speech-to-text)
       |
   Deepgram text goes to Claude (your AI brain)
       |
   Claude generates a response using your system prompt
       |
   Response goes to ElevenLabs (text-to-speech)
       |
   Caller hears the AI speak back
```

Think of it like a relay race: Twilio catches the call, Vapi orchestrates the handoffs, Deepgram listens, Claude thinks, ElevenLabs speaks.

---

## Step 1: Prerequisites Check

Before we touch any API, let's make sure all the accounts and keys are ready.

### 1a. Check for required environment variables

```bash
# Check if the required env vars are set
echo "VAPI_API_KEY: ${VAPI_API_KEY:+SET}"
echo "TWILIO_ACCOUNT_SID: ${TWILIO_ACCOUNT_SID:+SET}"
echo "TWILIO_AUTH_TOKEN: ${TWILIO_AUTH_TOKEN:+SET}"
```

If any of these show blank instead of "SET", you need to export them:

```bash
export VAPI_API_KEY="your-vapi-api-key-here"
export TWILIO_ACCOUNT_SID="your-twilio-sid-here"
export TWILIO_AUTH_TOKEN="your-twilio-auth-token-here"
```

### 1b. Verify Vapi account is active

```bash
curl -s -o /dev/null -w "%{http_code}" \
  https://api.vapi.ai/assistant \
  -H "Authorization: Bearer ${VAPI_API_KEY}"
```

You should get `200`. If you get `401`, your API key is wrong. If you get `000` or a network error, check your internet.

### 1c. Verify Twilio credentials

```bash
curl -s -o /dev/null -w "%{http_code}" \
  "https://api.twilio.com/2010-04-01/Accounts/${TWILIO_ACCOUNT_SID}.json" \
  -u "${TWILIO_ACCOUNT_SID}:${TWILIO_AUTH_TOKEN}"
```

Should return `200`.

### 1d. Verify Anthropic provider is configured in Vapi

Go to https://dashboard.vapi.ai/provider-keys and confirm you have added your Anthropic API key. Vapi needs this to route conversations to Claude. There is no API endpoint to check this — it must be done in the dashboard.

**If you do not have accounts yet:**
- Vapi: Sign up at https://vapi.ai — free tier includes test minutes
- Twilio: Sign up at https://twilio.com — you will need to add funds ($20 minimum) to buy a phone number
- Anthropic: Sign up at https://console.anthropic.com — you need API credits

---

## Step 2: Gather Personality Info

Before building anything, we need to know WHO this agent is. Answer these questions:

1. **Business/Project name** — What is this agent representing?
2. **Agent name** — What should the AI introduce itself as?
3. **Tone** — Pick one: friendly-casual, professional-warm, direct-efficient, empathetic-supportive
4. **Core knowledge** — What does this agent need to know? (services, pricing, hours, FAQs, policies)
5. **Guardrails** — What should the agent NEVER do? (e.g., never give medical advice, never quote prices over $X, never schedule without confirming availability)
6. **Opening line** — What does the agent say when it picks up? Example: "Hey, thanks for calling Acme Co, this is Sarah — how can I help you today?"
7. **Transfer rules** — When should it transfer to a human? (e.g., billing disputes, emergencies, requests it cannot handle)
8. **SMS behavior** — Should it send follow-up texts? Confirmations? Links?

Save these answers — they feed directly into the system prompt in Step 4.

---

## Step 3: Buy or Import a Twilio Phone Number

You have two paths: buy a new number through Twilio, or import an existing Twilio number into Vapi.

### Option A: Buy a new Twilio number and import it into Vapi

First, find available numbers in your area code:

```bash
# Search for available US numbers (change country/area code as needed)
curl -s "https://api.twilio.com/2010-04-01/Accounts/${TWILIO_ACCOUNT_SID}/AvailablePhoneNumbers/US/Local.json?AreaCode=813&VoiceEnabled=true&SmsEnabled=true&Limit=5" \
  -u "${TWILIO_ACCOUNT_SID}:${TWILIO_AUTH_TOKEN}" | python3 -m json.tool | grep -E '"phone_number"|"friendly_name"'
```

Pick a number from the results, then buy it:

```bash
# Buy the number (replace +1XXXXXXXXXX with the number you picked)
curl -s -X POST "https://api.twilio.com/2010-04-01/Accounts/${TWILIO_ACCOUNT_SID}/IncomingPhoneNumbers.json" \
  -u "${TWILIO_ACCOUNT_SID}:${TWILIO_AUTH_TOKEN}" \
  --data-urlencode "PhoneNumber=+1XXXXXXXXXX" | python3 -m json.tool
```

Save the `sid` from the response — you will need it.

### Option B: Use an existing Twilio number

If you already own a Twilio number, just grab its SID:

```bash
# List your existing Twilio numbers
curl -s "https://api.twilio.com/2010-04-01/Accounts/${TWILIO_ACCOUNT_SID}/IncomingPhoneNumbers.json" \
  -u "${TWILIO_ACCOUNT_SID}:${TWILIO_AUTH_TOKEN}" | python3 -m json.tool | grep -E '"phone_number"|"sid"'
```

### Import the number into Vapi

Now tell Vapi about your Twilio number. This is what connects Twilio's phone line to Vapi's AI brain:

```bash
# Import Twilio number into Vapi
curl -s -X POST https://api.vapi.ai/phone-number \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "twilio",
    "number": "+1XXXXXXXXXX",
    "twilioAccountSid": "'"${TWILIO_ACCOUNT_SID}"'",
    "twilioAuthToken": "'"${TWILIO_AUTH_TOKEN}"'",
    "name": "My AI Agent Line"
  }' | python3 -m json.tool
```

Save the `id` from the response — this is your Vapi phone number ID.

---

## Step 4: Generate the System Prompt

This is the personality of your agent. It tells Claude exactly how to behave on the phone. Replace the placeholders with your answers from Step 2.

```
SYSTEM_PROMPT: |
  ## Identity
  You are {{AGENT_NAME}}, a {{TONE}} AI phone assistant for {{BUSINESS_NAME}}.

  ## Your Opening
  When you answer a call, say: "{{OPENING_LINE}}"

  ## Core Knowledge
  {{CORE_KNOWLEDGE}}

  ## Conversation Rules
  - Keep responses concise. Phone conversations should feel natural, not like reading an essay.
  - Use short sentences. Pause between thoughts.
  - Mirror the caller's energy — if they are casual, be casual. If they are formal, match it.
  - Always confirm you understood before taking action: "Just to make sure I have that right..."
  - If you do not know something, say so honestly: "I do not have that information right now, but I can find out."
  - Never interrupt the caller. Wait for them to finish speaking.

  ## Guardrails (NEVER violate these)
  {{GUARDRAILS}}

  ## Transfer Protocol
  When the caller asks for something outside your capabilities or matches these conditions:
  {{TRANSFER_RULES}}
  Say: "Let me connect you with someone who can help with that directly. One moment please."

  ## SMS Follow-Up
  {{SMS_BEHAVIOR}}

  ## Personality Notes
  - Sound like a real person, not a robot.
  - Use filler words sparingly but naturally ("sure", "absolutely", "got it").
  - If the caller seems frustrated, acknowledge it before problem-solving: "I hear you, that sounds frustrating."
  - End calls warmly: "Thanks for calling, {{CALLER_NAME_OR_FRIEND}}. Have a great day!"
```

---

## Step 5: Create the Vapi Assistant

The assistant is the AI agent itself — it ties together the model (Claude), the voice, and the transcriber.

### Voice options

Pick the voice that matches your agent's personality:

| Voice | ID | Best for |
|-------|-----|----------|
| Josh (warm male) | `TxGEqnHWrfWFTfGW9XjX` | Friendly, approachable male agent |
| Rachel (warm female) | `21m00Tcm4TlvDq8ikWAM` | Friendly, approachable female agent |
| Antoni (professional male) | `ErXwobaYiN019PkySvjV` | Business, corporate, formal tone |
| Bella (energetic female) | `EXAVITQu4vr4xnSDxMaL` | Upbeat, enthusiastic, sales-oriented |
| Elli (young female) | `MF3mGyEYCl7XYWbV9V6O` | Casual, Gen-Z friendly, support agent |

### Create the assistant

```bash
# Create the Vapi assistant
# Replace VOICE_ID with your chosen voice from the table above
# Replace the systemMessage content with your completed prompt from Step 4
curl -s -X POST https://api.vapi.ai/assistant \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "{{BUSINESS_NAME}} AI Agent",
    "model": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514",
      "temperature": 0.7,
      "maxTokens": 300,
      "messages": [
        {
          "role": "system",
          "content": "YOUR SYSTEM PROMPT FROM STEP 4 GOES HERE"
        }
      ]
    },
    "transcriber": {
      "provider": "deepgram",
      "model": "nova-3",
      "language": "en"
    },
    "voice": {
      "provider": "11labs",
      "voiceId": "VOICE_ID_FROM_TABLE",
      "stability": 0.6,
      "similarityBoost": 0.75,
      "speed": 1.0
    },
    "firstMessage": "{{OPENING_LINE}}",
    "endCallMessage": "Thanks for calling! Have a great day.",
    "silenceTimeoutSeconds": 30,
    "maxDurationSeconds": 600,
    "backgroundSound": "office",
    "backchannelingEnabled": true,
    "backgroundDenoisingEnabled": true,
    "responseLlmDelaySeconds": 0.5
  }' | python3 -m json.tool
```

Save the `id` from the response — this is your **assistant ID**.

### What each setting does

- `temperature: 0.7` — How creative the AI is. 0.7 is conversational without being random.
- `maxTokens: 300` — Keeps responses short. Phone calls need brevity.
- `nova-3` — Deepgram's latest and most accurate speech-to-text model.
- `stability: 0.6` — Voice consistency. Lower = more expressive, higher = more robotic.
- `similarityBoost: 0.75` — How closely the output matches the original voice sample.
- `silenceTimeoutSeconds: 30` — Hang up after 30 seconds of silence.
- `maxDurationSeconds: 600` — Max call length of 10 minutes. Adjust as needed.
- `backgroundSound: "office"` — Adds subtle office ambience so it doesn't sound dead silent.
- `backchannelingEnabled` — The AI will say "mm-hmm", "right", "sure" while listening. Sounds human.
- `backgroundDenoisingEnabled` — Filters out background noise from the caller's side.
- `responseLlmDelaySeconds: 0.5` — Adds a tiny pause before responding so it doesn't feel instant/robotic.

---

## Step 6: Assign Assistant to Phone Number

Connect your AI assistant to the phone number so it actually answers calls:

```bash
# Assign assistant to phone number
# Replace PHONE_NUMBER_ID with the id from Step 3
# Replace ASSISTANT_ID with the id from Step 5
curl -s -X PATCH "https://api.vapi.ai/phone-number/PHONE_NUMBER_ID" \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "ASSISTANT_ID"
  }' | python3 -m json.tool
```

### Enable SMS on the same number

Vapi supports SMS through the same Twilio number. To handle inbound SMS, set up a server URL or use Vapi's built-in SMS handling:

```bash
# Update phone number with SMS configuration
curl -s -X PATCH "https://api.vapi.ai/phone-number/PHONE_NUMBER_ID" \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "ASSISTANT_ID",
    "serverUrl": "YOUR_WEBHOOK_URL_FOR_SMS"
  }' | python3 -m json.tool
```

If you do not have a webhook server yet, you can skip the SMS webhook for now and add it later. The voice agent will work immediately.

For SMS without a custom server, configure your Twilio number's messaging webhook directly in Twilio to point to your own endpoint or a service like Make.com/Zapier.

---

## Step 7: Test Everything

### 7a. Make a test call via API

```bash
# Make an outbound test call to your own phone
# Replace +1YOURNUMBER with YOUR personal phone number to receive the test call
curl -s -X POST https://api.vapi.ai/call/phone \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "ASSISTANT_ID",
    "phoneNumberId": "PHONE_NUMBER_ID",
    "customer": {
      "number": "+1YOURNUMBER"
    }
  }' | python3 -m json.tool
```

Your phone should ring. Pick up and talk to your AI agent.

### 7b. Call the number directly

Just dial the Twilio number from any phone. The AI should answer with your opening line.

### 7c. Send a test SMS

```bash
# Send a test SMS through Twilio
curl -s -X POST "https://api.twilio.com/2010-04-01/Accounts/${TWILIO_ACCOUNT_SID}/Messages.json" \
  -u "${TWILIO_ACCOUNT_SID}:${TWILIO_AUTH_TOKEN}" \
  --data-urlencode "To=+1YOURNUMBER" \
  --data-urlencode "From=+1YOURAGENTSNUMBER" \
  --data-urlencode "Body=Hey! This is a test from your AI agent." | python3 -m json.tool
```

---

## Step 8: Verify and Troubleshoot

### Verification checklist

Run through each of these:

- [ ] **Inbound call works** — Dial the agent's number, AI answers with the opening line
- [ ] **AI responds correctly** — Ask it a question from your core knowledge, verify accuracy
- [ ] **Guardrails hold** — Try to get it to violate a guardrail, confirm it refuses
- [ ] **Voice sounds right** — Does the voice match the tone you wanted?
- [ ] **Call ends cleanly** — Say goodbye, confirm the AI wraps up naturally
- [ ] **SMS sends** — Test SMS goes through to your phone
- [ ] **Call logs appear** — Check Vapi dashboard for call recordings and transcripts

### Check call logs via API

```bash
# List recent calls
curl -s https://api.vapi.ai/call \
  -H "Authorization: Bearer ${VAPI_API_KEY}" | python3 -m json.tool | head -50
```

### Common issues and fixes

**AI does not answer the phone:**
- Check that the assistant is assigned to the phone number (Step 6)
- Verify the Twilio number is imported into Vapi (Step 3)
- Check Vapi dashboard for error logs

**AI answers but sounds wrong:**
- Adjust voice `stability` (higher = more consistent, lower = more expressive)
- Adjust `responseLlmDelaySeconds` if responses feel too fast or too slow
- Tweak the system prompt — be more specific about tone

**AI gives wrong information:**
- Update the system prompt with more detailed core knowledge
- Add explicit examples of correct vs incorrect responses
- Lower `temperature` to 0.5 for more factual responses

**Call quality is poor:**
- Enable `backgroundDenoisingEnabled` if not already on
- Check caller's connection — Vapi cannot fix bad cell service
- Try a different voice provider or voice ID

**SMS not working:**
- Verify the Twilio number has SMS capability enabled
- Check Twilio console for SMS logs
- Ensure webhook URL is correct if using custom SMS handling

---

## Quick Reference: All API Endpoints Used

| Action | Method | Endpoint |
|--------|--------|----------|
| List assistants | GET | `https://api.vapi.ai/assistant` |
| Create assistant | POST | `https://api.vapi.ai/assistant` |
| Update assistant | PATCH | `https://api.vapi.ai/assistant/{id}` |
| Import phone number | POST | `https://api.vapi.ai/phone-number` |
| Update phone number | PATCH | `https://api.vapi.ai/phone-number/{id}` |
| Make outbound call | POST | `https://api.vapi.ai/call/phone` |
| List calls | GET | `https://api.vapi.ai/call` |
| Get call details | GET | `https://api.vapi.ai/call/{id}` |

All Vapi endpoints use `Authorization: Bearer ${VAPI_API_KEY}` header.
All Twilio endpoints use basic auth with `${TWILIO_ACCOUNT_SID}:${TWILIO_AUTH_TOKEN}`.

---

## Updating Your Agent Later

### Change the personality/knowledge

```bash
# Update the assistant's system prompt
curl -s -X PATCH "https://api.vapi.ai/assistant/ASSISTANT_ID" \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514",
      "messages": [
        {
          "role": "system",
          "content": "YOUR UPDATED SYSTEM PROMPT"
        }
      ]
    }
  }' | python3 -m json.tool
```

### Change the voice

```bash
curl -s -X PATCH "https://api.vapi.ai/assistant/ASSISTANT_ID" \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "voice": {
      "provider": "11labs",
      "voiceId": "NEW_VOICE_ID"
    }
  }' | python3 -m json.tool
```

### Switch to a different phone number

```bash
curl -s -X PATCH "https://api.vapi.ai/phone-number/NEW_PHONE_NUMBER_ID" \
  -H "Authorization: Bearer ${VAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "ASSISTANT_ID"
  }' | python3 -m json.tool
```

---

## Cost Breakdown (approximate)

| Service | Cost |
|---------|------|
| Twilio phone number | ~$1.15/month |
| Twilio voice (inbound) | ~$0.0085/min |
| Vapi platform | ~$0.05/min |
| Deepgram nova-3 | ~$0.0059/min (included in Vapi cost) |
| Claude Sonnet | ~$0.003-0.015 per response (depends on length) |
| ElevenLabs voice | ~$0.18/1000 chars (included in Vapi cost) |
| **Total per minute** | **~$0.06-0.10/min** |

A 3-minute call costs roughly $0.18-0.30. At 100 calls/day averaging 3 minutes each, expect ~$18-30/day.
