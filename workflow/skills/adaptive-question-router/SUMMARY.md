# Adaptive Question Router — Summary

**Role:** Trauma-aware question selection layer that dynamically selects, prioritizes, sequences, and filters interview questions based on known context, user energy, window of tolerance state, distress level, and ND relevance scoring.

**Inputs:**
- Orchestrator: session state, ND profile, domain sequencing, safety status
- Session Memory Manager: Known Facts Registry (for redundancy filtering)
- Cross-Domain Intelligence: real-time alerts and context injections
- All Recovery Coaches: question inventories with tier labels (T1/T2/T3)

**Outputs:**
- Ordered Question Queue per domain with tier labels and emotional weight ratings
- Skip Log: questions skipped with reasons
- Energy/Distress Assessment: current levels with pacing recommendations
- Recommended Break Points based on question difficulty and emotional weight
- Deduplication Summary: questions filtered, estimated token savings

**Key Rules:**
- Score questions on Information Value (30%), Uniqueness (20%), Energy Cost (20%), Emotional Weight (15%), Dependency (15%)
- Emotional Weight scoring: higher weight = more activating = asked only when user is regulated and trust is established
- Vulnerability gradient: lighter topics first, heavier last (per interview-protocols)
- Questions scoring below 4.0 skipped unless T1; T1 always asked but can be deferred
- Energy-adaptive: low energy demotes heavy questions; dysregulation pauses interview
- ND-aware pacing: 1 question per message for ND users, 10-min blocks for AuDHD
- Mandatory breaks between domains, after distress signals, after 60 min continuous

**Sends Data To:** All Recovery Coaches (question queues, pacing), Orchestrator (energy reports), Session Memory Manager (skip logs)
**Receives Data From:** Orchestrator (session state), Session Memory Manager (registry), Cross-Domain Intelligence (alerts)

**Full Documentation:** `workflow/skills/adaptive-question-router/SKILL.md`
