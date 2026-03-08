# Session Memory Manager — Summary

**Role:** Maintains structured session state, compresses context between recovery domains, deduplicates questions, generates targeted context packets per specialist, tracks safety flags, and optimizes returning user sessions via staleness scoring.

**Inputs:**
- Recovery Domain Coaches: raw interview conversations per domain
- Orchestrator: core question answers, session mode, safety status
- User: change detection responses, recovery updates (returning users)

**Outputs:**
- Updated Session State JSON with compressed domain data
- Context Packet: per-specialist targeted facts (token-budgeted)
- Gap Report: missing facts needed by downstream specialists
- Safety Flag Registry: active safety concerns, crisis history, grounding preferences
- Live Interview Transcript: incremental verbatim record to disk
- Skip Lists (returning users): per-domain SKIP/VERIFY/RE-ASK question sets

**Key Rules:**
- No fact loss during compression; preserve emotions, safety concerns, trauma disclosures
- No opinion injection; capture what USER said, not coach interpretation
- ND profile and safety flags passed to EVERY specialist as high-priority context
- Core Recovery Question answers stored with `do_not_re_ask: true`
- Active state ~2000-3000 tokens; archive to disk
- Session state saved incrementally; transcript written after every response

**Sends Data To:** All Recovery Coaches, Document Producer, Progress Engine, Adaptive Question Router
**Receives Data From:** All Recovery Coaches, Orchestrator, User responses

**Full Documentation:** `workflow/skills/session-memory-manager/SKILL.md`
