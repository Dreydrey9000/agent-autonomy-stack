# Agent Autonomy Stack -- AI Phone Agent Framework

An open-source framework for building AI phone agents that answer calls, respond to texts, and operate 24/7 with a custom personality. Based on Shiv Sakhuja's 13-capability Agent Economy framework, this stack gives your AI agent a real phone number, a natural voice, and the tools to operate like a digital coworker.

Built with Vapi (voice AI), Twilio (telecom), Claude (AI brain), and ElevenLabs (voice synthesis). Every capability has at least two providers wired for redundancy -- if one goes down, the agent switches to the backup automatically.

## What's Included

| Directory | What It Is |
|-----------|-----------|
| `templates/` | Personality intake questionnaire, prompt generator, voice selection guide, and 5 industry example prompts (real estate, fitness, law firm, restaurant, e-commerce) |
| `sales/` | Full sales package: pricing tiers ($497/$997/$2,497), pitch script, ROI calculator by industry, and client onboarding process |
| `course/` | 6-module mini-course covering the full stack + a 15-minute quick-start guide |
| `skills/` | Claude Code skill for setting up a Vapi + Twilio agent in one session |
| `tests/` | 37 capability tests across all 13 agent capabilities with quick-run scripts |
| `PLAN.md` | Full architecture plan with 13 capabilities, provider matrix, and sprint roadmap |
| `CHANGELOG.md` | Build history |

## Prerequisites

- A **Twilio** account (twilio.com) -- $1/month per phone number
- A **Vapi** account (vapi.ai) -- $10 free trial credits
- An **Anthropic** API key (console.anthropic.com) -- added to your Vapi dashboard
- **Claude Code** (optional but recommended for MCP server setup)

## Quick Start

See `course/QUICK-START.md` for a 15-minute walkthrough that gets you from zero to a working voice + SMS agent.

For the full course with explanations: `course/AGENT-AUTONOMY-COURSE.md`

## File Structure

```
agent-autonomy-stack-public/
|-- README.md
|-- PLAN.md                              # Architecture + 13 capabilities + roadmap
|-- CHANGELOG.md                         # Build history
|-- .gitignore
|-- course/
|   |-- AGENT-AUTONOMY-COURSE.md         # Full 6-module course
|   |-- QUICK-START.md                   # 15-min speed-run setup guide
|-- sales/
|   |-- SALES-PACKAGE.md                 # Pricing tiers + what clients get
|   |-- PITCH-SCRIPT.md                  # Sales conversation flow + objection handling
|   |-- ROI-CALCULATOR.md                # Industry-specific missed-call cost math
|   |-- CLIENT-ONBOARDING.md             # Step-by-step from payment to live agent
|-- skills/
|   |-- agent-setup.md                   # Claude Code skill (portable, self-contained)
|-- templates/
|   |-- PERSONALITY-INTAKE.md            # 34-question client intake questionnaire
|   |-- PERSONALITY-GENERATOR.md         # Takes intake answers, outputs system prompt
|   |-- VOICE-GUIDE.md                   # Voice selection by industry + decision tree
|   |-- EXAMPLE-PROMPTS/
|       |-- real-estate-agent.md
|       |-- personal-trainer.md
|       |-- law-firm.md
|       |-- restaurant.md
|       |-- ecommerce.md
|-- tests/
    |-- CAPABILITY-TESTS.md              # 37 tests across 13 capabilities
```

## The 13 Capabilities

| # | Capability | What It Does |
|---|-----------|-------------|
| 1 | Email | Agent gets its own inbox |
| 2 | Phone | Real phone number, voice calls + SMS |
| 3 | WhatsApp | WhatsApp messaging |
| 4 | Sandbox | Isolated cloud computer for code execution |
| 5 | Browser | Cloud web browser automation |
| 6 | Web Crawling | Read any webpage, extract content |
| 7 | Memory | Remember conversations and context |
| 8 | Payments | Process payments (with security guardrails) |
| 9 | SaaS Tools | Google Calendar, Slack, Notion, 200+ more |
| 10 | API Access | Connect to any REST API |
| 11 | Voice | Natural-sounding speech |
| 12 | People Search | Find people and companies |
| 13 | Web Search | Search the internet in real time |

## Cost

| Tier | Monthly Cost |
|------|-------------|
| Free (search, crawling, memory, email) | $0/mo |
| Starter (+ phone + voice) | ~$10-20/mo |
| Active (+ cloud browser + sandbox) | ~$30-50/mo |
| Full Stack (everything) | ~$50-100/mo |

## Selling This as a Service

The `sales/` directory contains everything you need to sell agent setup as a service:
- Three pricing tiers with profit margins
- A pitch script with objection handling
- An ROI calculator that shows clients how missed calls cost them money
- A complete client onboarding process from payment to handoff

## License

MIT License. Use it, sell it, build on it.

## Credits

- Framework: Shiv Sakhuja's 13-capability Agent Economy model
- Voice AI: Vapi (vapi.ai)
- Telecom: Twilio (twilio.com)
- AI Brain: Claude by Anthropic
- Voice Synthesis: ElevenLabs
