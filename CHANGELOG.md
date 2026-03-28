# Changelog -- Agent Autonomy Stack

## [2026-03-28] -- Overnight Session: SMS Fix + Full Package Build

### Added
- **Vapi+Twilio integration** -- Voice agent now handles voice AND SMS on the same number
- **Personality templates system** -- 8 files: intake questionnaire, prompt generator, voice guide, 5 industry example prompts
- **Capability test plan** -- 37 tests across all 13 capabilities with quick-run scripts
- **Sales package** -- 4 files: pricing tiers ($497/$997/$2497), pitch script, client onboarding, ROI calculator
- **Portable skill** -- agent-setup.md, self-contained Claude Code skill for anyone to set up their own agent
- **Mini-course** -- 6-module course + 15-min quick-start guide
- **Morning report** -- Documented the Vapi migration

### Changed
- **PLAN.md** -- Phone capability marked COMPLETE with Vapi+Twilio primary, AgentPhone fallback
- **Memory** -- Project memory updated with new architecture

### Fixed
- **SMS reply problem** -- Agent can now text back (was the #1 blocker). Vapi handles inbound SMS via webhook, outbound via Twilio API

## [2026-03-27] -- Initial Build: 6 MCP Servers + Voice Agent

### Added
- Wired 6 new MCP servers (AgentPhone, Orthogonal, Vapi, E2B, Browserbase, AgentMail)
- Created voice agent with 11labs-Jason voice
- Iterated personality through 6 versions
- AgentMail inbox configured
- Research summary v2 with deep research on all providers
- MCP config reference docs
