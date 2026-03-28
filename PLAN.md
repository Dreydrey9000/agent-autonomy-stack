# Agent Autonomy Stack -- Full Digital Coworker Plan

> Based on Shiv Sakhuja's Agent Infrastructure framework
> For: Your AI agents
> Status: Framework ready. Voice+SMS operational via Vapi+Twilio. Fallback voice via AgentPhone. 6 MCP servers wired.
> Created: 2026-03-25
> Updated: 2026-03-28

## The Rule

Every capability gets AT LEAST two providers wired. Primary + fallback.
If one breaks, the agent switches to the next. No single points of failure.

---

## 13 Capabilities -- Full Stack with Redundancy

### 1. EMAIL -- Agents can have email accounts
| Provider | Status | Role |
|----------|--------|------|
| AgentMail (@agentmail) | **TO WIRE** | Primary -- agent-owned inboxes |
| Gmail MCP (Composio) | INSTALLED | Fallback -- send from your Gmail |
| Apple Mail MCP | INSTALLED | Fallback #2 -- native Mac mail |
| Resend API | **TO WIRE** | Programmatic transactional email |

**Action:** Sign up AgentMail and create agent inboxes (e.g., agent@YOUR_DOMAIN)
**Why AgentMail over just Gmail:** Agents get their OWN inbox. No mixing with your personal mail. Clean separation.

---

### 2. PHONE -- Agents can have phone numbers
| Provider | Status | Role |
|----------|--------|------|
| Vapi + Twilio | **LIVE** | Primary -- +1YOUR_AGENT_NUMBER -- voice AND SMS, same number |
| AgentPhone (@tryagentphone) | **LIVE** | Fallback -- +1YOUR_FALLBACK_NUMBER -- voice only (no outbound SMS) |

**Status:** COMPLETE. Your agent handles voice calls AND texts on the same number.

---

### 3. WHATSAPP -- Agents can message on WhatsApp
| Provider | Status | Role |
|----------|--------|------|
| Kapso (@andresmatte) | **INSTALLED** | Primary -- WhatsApp automation workflows |
| WhatsApp Business API (Composio) | INSTALLED | Fallback -- direct API |
| Twilio WhatsApp | **TO WIRE** | Fallback #2 -- if Kapso goes down |

**Status: COVERED.** Two providers already wired. Add Twilio WhatsApp as third option.

---

### 4. COMPUTER/SANDBOX -- Agents can have their own computers
| Provider | Status | Role |
|----------|--------|------|
| E2B (@e2b) | **TO WIRE** | Primary -- cloud sandboxes, code execution |
| Daytona (@daytonaio) | **TO WIRE** | Alternative -- full dev environments |
| Vercel Sandbox | Available via skill | Fallback -- ephemeral Firecracker microVMs |
| mac-use-mcp | INSTALLED | Local -- full Mac control (your machine) |

**Action:** Wire E2B for cloud sandboxes (agents can spin up isolated environments without touching your Mac). Daytona for heavier dev work.

---

### 5. BROWSER -- Agents can use web browsers
| Provider | Status | Role |
|----------|--------|------|
| Playwright MCP | INSTALLED | Primary -- headless + Chrome profile |
| Chrome DevTools MCP | INSTALLED | Primary #2 -- DevTools protocol, debugging |
| Browserbase (@browserbase) | **TO WIRE** | Cloud fallback -- when local Playwright fails |
| Browser Use (@browser_use) | **TO WIRE** | AI-native browser automation |
| Hyperbrowser (@hyperbrowser) | **TO WIRE** | Fallback #3 -- another cloud browser option |
| mac-use-mcp | INSTALLED | Nuclear option -- screen control |

**Status: PARTIALLY COVERED.** Local browsing is solid. Need cloud browser fallback for when Playwright gets blocked or Mac is asleep.
**Action:** Wire Browserbase as cloud fallback. Evaluate Browser Use for AI-native browsing.

---

### 6. WEB CRAWL -- Agents can crawl the web without a browser
| Provider | Status | Role |
|----------|--------|------|
| Firecrawl MCP | INSTALLED | Primary -- scrape, crawl, extract |
| Tavily MCP | INSTALLED (credits exhausted) | Fallback -- search + extract |
| Exa MCP | INSTALLED | Fallback #2 -- semantic search |
| WebFetch (built-in) | INSTALLED | Basic -- simple page fetch |

**Status: COVERED.** 4 providers. Replenish Tavily credits.

---

### 7. MEMORY -- Agents can remember things
| Provider | Status | Role |
|----------|--------|------|
| Super Memory MCP (@mem0ai) | INSTALLED | Primary -- long-term agent memory |
| Claude Memory System (file-based) | INSTALLED | Built-in -- conversation persistence |
| People Hub | INSTALLED | Specialized -- relationship memory |
| Convex (app-level) | Available | App-specific persistent state |

**Status: FULLY COVERED.** Best-in-class setup. Multiple memory layers.

---

### 8. PAYMENTS -- Agents can pay for things
| Provider | Status | Role |
|----------|--------|------|
| Kite (@GoKiteAI) | **TO WIRE** | Primary -- agent payment rails |
| Sponge (@PayspongeLabs) | **TO WIRE** | Alternative -- agent payments |
| Stripe (Composio) | INSTALLED | Fallback -- programmatic charges (your account) |

**Action:** Research Kite vs Sponge. Wire BOTH. Hard spending limits per agent.
**SECURITY REQUIREMENT:**
- Daily spend cap per agent ($10/day default)
- Approval required for anything > $25
- Owner gets SMS notification on every charge
- Kill switch to freeze all agent spending instantly

---

### 9. SAAS TOOLS -- Agents can use your SaaS tools
| Provider | Status | Role |
|----------|--------|------|
| Composio (via Rube MCP) | INSTALLED | Primary -- 200+ SaaS integrations |
| Native MCP servers | INSTALLED | Direct -- GitHub, Notion, Slack, etc. |
| Orthogonal (@orthogonal_sh) | **TO WIRE** | Fallback -- universal API access |

**Status: MOSTLY COVERED.** Composio + native MCPs handle everything. Wire Orthogonal as universal API fallback.

---

### 10. API ACCESS -- Agents can access APIs easily
| Provider | Status | Role |
|----------|--------|------|
| Orthogonal (@orthogonal_sh) | **TO WIRE** | Primary -- simplified API access for agents |
| Composio | INSTALLED | Fallback -- pre-built API integrations |
| Direct HTTP (fetch/curl) | INSTALLED | Manual -- any API via code |

**Action:** Wire Orthogonal. It's specifically built for agents to discover and call APIs.

---

### 11. VOICE -- Agents can have a voice
| Provider | Status | Role |
|----------|--------|------|
| ElevenLabs | INSTALLED (skill) | Primary -- TTS, voice cloning |
| Vapi (@Vapi_AI) | **TO WIRE** | Primary for calls -- AI voice phone calls |
| OpenAI TTS | Available via AI Gateway | Fallback -- basic TTS |
| Azure TTS | **TO WIRE** | Fallback #2 -- enterprise TTS |

**Status: PARTIALLY COVERED.** Can generate speech. Need Vapi for actual phone conversations.

---

### 12. PEOPLE SEARCH -- Agents can search for people and companies
| Provider | Status | Role |
|----------|--------|------|
| Exa MCP | INSTALLED | Primary -- semantic people/company search |
| Sixtyfour (@sixtyfourai) | **TO WIRE** | Specialized -- people + company search |
| IG Intelligence | INSTALLED | Specialized -- Instagram profiles |
| People Hub | INSTALLED | Local -- relationship database |
| LinkedIn (Composio) | INSTALLED | Professional profiles |
| Indeed MCP | INSTALLED | Job/company data |

**Status: MOSTLY COVERED.** Wire Sixtyfour for dedicated people search to complement Exa.

---

### 13. WEB SEARCH -- Agents can search the web
| Provider | Status | Role |
|----------|--------|------|
| Exa MCP | INSTALLED | Primary -- semantic, AI-native search |
| Perplexity MCP | INSTALLED | Primary #2 -- reasoning search |
| Gemini Grounding MCP | INSTALLED | Fallback -- Google search |
| Tavily MCP | INSTALLED (needs credits) | Fallback #2 -- research search |
| Firecrawl search | INSTALLED | Fallback #3 -- web search via Firecrawl |

**Status: FULLY COVERED.** 5 search providers. Best setup possible.

---

## Gap Summary -- What to Wire

### MUST WIRE (Core gaps)
1. **AgentMail** -- agent-owned email inboxes
2. **Kite + Sponge** -- agent payment rails (wire BOTH, pick best)
3. **AgentPhone + Vapi** -- agent phone numbers + AI voice calls
4. **E2B** -- cloud sandboxes for agents

### SHOULD WIRE (Redundancy)
5. **Browserbase** -- cloud browser fallback
6. **Orthogonal** -- universal API access
7. **Sixtyfour** -- dedicated people search
8. **Browser Use** -- AI-native browser automation

### NICE TO HAVE (Extra fallbacks)
9. **Daytona** -- full dev environments
10. **Hyperbrowser** -- additional cloud browser
11. **Twilio WhatsApp** -- third WhatsApp option
12. **Azure TTS** -- additional voice option

---

## Execution Order (When Credits Available)

### Sprint 1: Identity (agents become addressable)
- [ ] AgentMail -- create inboxes for your agents
- [ ] AgentPhone -- get phone numbers for key agents
- [ ] Wire Vapi -- so agents can make/receive calls

### Sprint 2: Autonomy (agents can act independently)
- [ ] E2B -- cloud sandboxes
- [ ] Kite + Sponge -- payment rails (Security review FIRST)
- [ ] Orthogonal -- universal API access

### Sprint 3: Redundancy (no single points of failure)
- [ ] Browserbase -- cloud browser fallback
- [ ] Sixtyfour -- people search
- [ ] Browser Use -- AI-native browsing
- [ ] Replenish Tavily credits

### Sprint 4: Agent Config
- [ ] Create AGENT_CAPABILITIES.md per agent
- [ ] Wire capability router -- agents know their own tools
- [ ] Build fallback chains -- if Tool A fails, auto-try Tool B
- [ ] Test every capability end-to-end

---

## Per-Agent Capability Profile (Target State)

### Agent 1 (Operations + Outreach)
```
EMAIL: agent@YOUR_DOMAIN (AgentMail) -> fallback: Gmail MCP
PHONE: +1-XXX-XXX-XXXX (AgentPhone) -> fallback: Twilio
WHATSAPP: Kapso -> fallback: WhatsApp Business API
BROWSER: Playwright -> fallback: Browserbase
MEMORY: Super Memory + Claude Memory + People Hub
SEARCH: Exa + Perplexity + Gemini + Firecrawl
VOICE: ElevenLabs + Vapi
SAAS: Composio (full access)
PAYMENTS: Kite ($10/day cap) -> requires approval > $25
SANDBOX: E2B -> fallback: Vercel Sandbox
```

### Agent 2 (Systems + Architecture)
```
EMAIL: agent2@YOUR_DOMAIN (AgentMail)
BROWSER: Playwright -> Browserbase
MEMORY: Super Memory + Claude Memory
SEARCH: Exa + Perplexity + Gemini
SAAS: Composio (GitHub, Notion)
SANDBOX: E2B + Daytona (full dev environments)
PAYMENTS: NONE (this agent doesn't spend money)
```

### Agent 3 (Content + Research)
```
EMAIL: agent3@YOUR_DOMAIN (AgentMail)
BROWSER: Playwright -> Browserbase -> Browser Use
MEMORY: Super Memory + People Hub
SEARCH: ALL providers (research-heavy role)
VOICE: ElevenLabs (content narration)
SAAS: Composio (social platforms, Notion)
PAYMENTS: NONE
```

---

## Security Rules (Non-Negotiable)

1. **Payment agents need explicit approval for charges > $25**
2. **Daily spend caps enforced per agent**
3. **Owner gets SMS on every payment**
4. **Kill switch to freeze all agent spending**
5. **Agent emails cannot impersonate you** -- must identify as AI
6. **Phone calls must disclose AI identity** (legal requirement)
7. **No agent can delete data without approval**
8. **All agent actions logged to Super Memory**
