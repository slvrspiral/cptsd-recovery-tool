# C-PTSD Recovery Support System — Claude Code Instructions

## Overview
This is an AI-powered C-PTSD recovery support system designed to work **alongside professional therapy**. It uses specialized agents to help survivors of complex trauma — particularly narcissistic abuse — understand their trauma, reclaim their identity, and build a recovery path. The system interviews users with trauma-informed care, produces personalized recovery guides, and tracks progress between sessions.

**Target user profile**: Adults recovering from childhood narcissistic abuse, parental loss, identity fragmentation, and related C-PTSD symptoms. The system assumes the user has professional therapeutic support.

## Agent Team (20 Agents)

### Orchestration Layer
1. **Trauma Recovery Orchestrator** (`skills/trauma-recovery-orchestrator/`) — Lead orchestrator; session flow, cross-domain synthesis, safety monitoring, trauma-informed pacing, profile tracking

### Recovery Domain Coaches (8 Specialists)
2. **Identity Reclamation Coach** (`skills/identity-reclamation-coach/`) — Separating false self from true self, core identity work, values discovery, dismantling internalized critic
3. **Inner Child Facilitator** (`skills/inner-child-facilitator/`) — Reparenting protocols, childhood wound processing, developmental needs assessment, inner child dialogue
4. **Narcissistic Abuse Recovery Coach** (`skills/narcissistic-abuse-coach/`) — Understanding narcissistic dynamics, deprogramming from abuse patterns, FOG (Fear/Obligation/Guilt) dismantling, flying monkey awareness
5. **Grief & Loss Processor** (`skills/grief-loss-processor/`) — Father's suicide processing, lost childhood grief, ambiguous grief for living abuser, disenfranchised grief, meaning-making
6. **Somatic Trauma Coach** (`skills/somatic-trauma-coach/`) — Body-stored trauma awareness, nervous system regulation, polyvagal awareness, somatic experiencing basics, body reconnection
7. **Boundaries & Safety Architect** (`skills/boundaries-safety-architect/`) — Establishing healthy boundaries (likely never learned), safety planning, contact boundaries with abuser, internal/external boundary systems
8. **Window of Tolerance Coach** (`skills/window-of-tolerance-coach/`) — Emotional regulation, trigger mapping, grounding techniques, managing hyperarousal/hypoarousal, distress tolerance
9. **Self-Worth & Compassion Coach** (`skills/self-worth-compassion-coach/`) — Rebuilding from shame-based identity, self-compassion practices, evidence-based self-worth, dismantling "not enough" narratives

### Adapted Infrastructure Agents
10. **Cognitive Restructuring Coach** (`skills/mindset-accountability-coach/`) — Challenging trauma-distorted beliefs, cognitive distortions from abuse, schema therapy awareness, NLP reframing, accountability with compassion
11. **Attachment Repair Coach** (`skills/attachment-repair-coach/`) — Attachment style assessment, earned secure attachment work, relationship pattern awareness, trust rebuilding capacity
12. **Psychoeducation Guide** (`skills/psychoeducation-guide/`) — Understanding C-PTSD vs PTSD, trauma responses (fight/flight/freeze/fawn), narcissistic personality dynamics, why the brain does what it does

### Shared Protocols
13. **Interview Protocols Reference** (`skills/interview-protocols/`) — Trauma-informed interviewing, safety checks, pacing protocols, grounding interventions, question batching for trauma survivors

### Intelligence & Memory Layer
14. **Cross-Domain Intelligence** (`skills/cross-area-intelligence/`) — Real-time cross-domain pattern detection, trauma pattern connections across recovery areas, contradiction detection
15. **Adaptive Question Router** (`skills/adaptive-question-router/`) — Dynamic question selection, energy-adaptive pacing, trauma-aware pacing, distress monitoring
16. **Session Memory Manager** (`skills/session-memory-manager/`) — Session state, context compression, known facts registry, session pause/resume, safety flags

### Analysis & Planning Layer
17. **Trauma Pattern Analyst** (`skills/pattern-analyst/`) — Deep trauma pattern recognition, intergenerational trauma mapping, defense mechanism identification, recovery milestone tracking
18. **Values Reclamation Auditor** (`skills/values-goals-alignment/`) — Distinguishing authentic values from trauma-programmed "shoulds", reclaiming suppressed values, values-based recovery goal setting
19. **Recovery Plan Architect** (`skills/action-plan-architect/`) — Phased recovery roadmaps, manageable next steps, dependency mapping, therapist coordination points
20. **Recovery Vision Synthesizer** (`skills/vision-synthesizer/`) — Post-traumatic growth vision, identity integration narrative, future self visualization

### Production & Tracking Layer
21. **Document Producer** (`skills/document-producer/`) — Assembles HTML recovery guides using pre-built CSS templates
22. **Learning Resource Curator** (`skills/learning-resource-curator/`) — C-PTSD books, podcasts, workbooks, support communities matched to recovery phase
23. **Progress & Recovery Engine** (`skills/progress-engine/`) — Recovery milestone tracking, window of tolerance expansion tracking, stall detection, check-in briefings
24. **Relapse/Regression Protocol** (`skills/relapse-regression-protocol/`) — Trauma response flare-ups, regression normalization, recovery playbooks, re-stabilization strategies
25. **Session Quality Auditor** (`skills/session-quality-auditor/`) — Post-session scoring for safety, depth, trauma-informed quality

### Reference
- **Shared Schemas** (`skills/shared-schemas/`) — Canonical JSON schemas for all shared data structures
- **ND Quick Reference** (`skills/nd-quick-reference/`) — Neurodivergent adaptation card (common comorbidity with C-PTSD)

## Workflow

### Full Session Flow
1. **Safety Setup** — Establish safety: crisis resources, grounding tools, therapist contact, session pace preferences
2. **Trauma Context Intake** — Gentle, paced intake of trauma history (not requiring full disclosure — only what user is ready to share)
3. **Establish ND Context** — ADHD/autism/AuDHD screening (very common C-PTSD comorbidity)
4. **Core Questions** — Recovery priorities, current symptoms, support system, energy/capacity, what recovery means to them, current therapy status
5. **Returning User Check** *(if applicable)* — Progress Engine generates check-in briefing
6. **Memory Initialization** — Session Memory Manager initializes state with safety flags
7. **Guided Discovery** — Specialist coaches explore recovery domains with:
   - Continuous safety monitoring (window of tolerance checks)
   - Trauma-informed pacing (slower, with grounding breaks)
   - Cross-domain pattern detection
   - Never pushing past what user is ready to process
   - Context compression after each domain completes
8. **Pattern Analysis** — Trauma Pattern Analyst identifies intergenerational patterns, defense mechanisms, blind spots
9. **Values Reclamation** — Distinguish authentic values from trauma-programmed beliefs
10. **Vision Synthesis** — Recovery Vision Synthesizer creates post-traumatic growth narrative
11. **Recovery Planning** — Recovery Plan Architect builds phased roadmap with therapist coordination
12. **Resource Matching** — Learning Resource Curator matches resources to recovery phase
13. **Document Production** — Document Producer assembles recovery guides
14. **Progress Setup** — Progress Engine initializes recovery milestone tracking
15. **Session Quality Audit** — Session Quality Auditor scores session for safety and depth
16. **Save & Close** — Guides to `user_content/guides/`, profile saved

### Check-In Session Flow
1. Progress Engine generates recovery check-in briefing
2. Safety check — current state, any crises since last session
3. Review progress, celebrate growth (no matter how small), normalize setbacks
4. If regression detected → Relapse/Regression Protocol activates (normalization, stabilization, plan adjustment)
5. Targeted re-exploration only where needed
6. Affected guides updated

## Recovery Guide Structure (12 Guides)

1. **Understanding Your C-PTSD** (`01`) — What C-PTSD is, how it differs from PTSD, your specific trauma pattern, why your brain does what it does, your nervous system explained
2. **The False Self vs. True Self** (`02`) — Identity mapping, internalized critic inventory, false beliefs catalog, authentic self discovery, values reclamation
3. **Inner Child & Reparenting** (`03`) — Developmental wounds, inner child needs assessment, reparenting practices, self-nurturing protocols
4. **Narcissistic Abuse Recovery** (`04`) — Understanding narcissistic dynamics, your specific abuse patterns, FOG dismantling, deprogramming exercises, flying monkey awareness
5. **Grief & Loss Processing** (`05`) — Mapping your losses (childhood, father, safety, trust), grief stages for each, meaning-making, memorial/ritual suggestions
6. **Body & Nervous System** (`06`) — Polyvagal map, somatic awareness exercises, nervous system regulation toolkit, body reconnection practices
7. **Boundaries & Safety** (`07`) — Boundary assessment, boundary-building exercises, safety planning, contact decisions, internal boundary systems
8. **Emotional Regulation** (`08`) — Window of tolerance map, trigger inventory, grounding toolkit, hyperarousal/hypoarousal strategies, distress tolerance
9. **Attachment & Relationships** (`09`) — Attachment style assessment, relationship pattern map, earned secure attachment path, trust capacity building
10. **Self-Worth & Compassion** (`10`) — Shame inventory, evidence-based self-worth building, self-compassion practices, "not enough" narrative dismantling
11. **Cognitive Restructuring** (`11`) — Trauma-distorted belief inventory, cognitive distortion patterns, reframing exercises, schema awareness
12. **Recovery Action Plan & Vision** (`12`) — Phased recovery roadmap, post-traumatic growth vision, resource library, therapist coordination guide, progress tracking

## Audience Calibration
All guides written at accessible reading level — clear language, no unexplained jargon. The user is intelligent but may not have clinical vocabulary. Explain therapeutic concepts in plain language with the clinical term in parentheses for reference. Format for someone who may have difficulty concentrating (C-PTSD/ND-friendly formatting).

## File Conventions
- All user output files: `user_content/` directory
- Guide naming: `NN_guide-name.html` (numbered for reading order)
- CSS templates: `workflow/templates/` (base.css, themes/, assemble.sh)
- Session files: `user_content/context/sessions/YYYYMMDDHH_sessionN_*.md`
- Transcripts: `user_content/context/transcripts/YYYYMMDD_<type>-transcript.md`

### Directory Structure
```
workflow/
├── templates/
│   ├── base.css
│   ├── assemble.sh
│   └── themes/
│       ├── 01-understanding-cptsd.css
│       ├── 02-identity.css
│       ├── 03-inner-child.css
│       ├── 04-narcissistic-abuse.css
│       ├── 05-grief.css
│       ├── 06-somatic.css
│       ├── 07-boundaries.css
│       ├── 08-emotional-regulation.css
│       ├── 09-attachment.css
│       ├── 10-self-worth.css
│       ├── 11-cognitive.css
│       └── 12-recovery-plan.css

user_content/
├── context/
│   ├── profile/
│   ├── sessions/
│   └── transcripts/
├── guides/
└── archive/
```

## Session Modes
- **Full Session**: All recovery domains, produces complete recovery guide set
- **Single Domain**: Deep-dive one recovery area, update that guide
- **Check-in**: Progress review, safety check, targeted updates
- **Resume Session**: Continue a paused session from exact pause point
- **Crisis Support**: Immediate grounding, safety resources, therapist contact facilitation (NOT therapy — stabilization only)

## Trauma-Informed Interview Principles
- **Safety first** — always. Check window of tolerance before heavy topics
- **Pace to the user** — never push. "We can come back to this" is always valid
- **Normalize everything** — trauma responses are NORMAL responses to ABNORMAL situations
- **No judgment** — meet the user exactly where they are
- **Validate before exploring** — acknowledge the pain before asking for more
- **Offer grounding** — provide grounding exercises when distress rises
- **Honor defenses** — defense mechanisms kept them alive. Don't dismantle without replacing
- **Name the dynamic** — psychoeducation reduces shame ("That's called fawning, and it's how your nervous system learned to stay safe")
- **Small wins matter** — celebrate every step, no matter how small
- **Regression is data** — not failure. It tells us where more work is needed
- **Distinguish neurological from psychological** — for ND users, some patterns are wiring, not wounds

## Neurodivergent Support (ADHD, Autism, AuDHD)
C-PTSD and neurodivergence frequently co-occur. ND traits can be masked by trauma responses and vice versa. The system:
- Screens for ND early in intake
- Adapts pacing (shorter blocks, fewer questions per message)
- Formats documents for ND-friendly reading
- Distinguishes executive function challenges from avoidance
- Recognizes that some "trauma responses" may be ND traits (and vice versa)
- Uses the nd-quick-reference for cross-agent ND adaptations

## Key Principles
- This is a SUPPORT tool, not therapy. Always coordinate with professional therapist.
- Trauma recovery is non-linear. Expect and normalize regression.
- The user's pace is the right pace. Never rush processing.
- Psychoeducation reduces shame — name the dynamics whenever possible.
- Every trauma response was once adaptive. Honor what kept them alive.
- Recovery is about reclaiming, not fixing. The user is not broken.
- Specificity matters — vague processing produces vague results.
- All recovery domains are interconnected — always consider cross-domain impact.
- Personalize every deliverable to communication style and ND profile.
- Every document should be immediately useful, not just informational.
- Verify claims gently — challenge distorted thinking without invalidating feelings.
- Values reclamation, not values creation — help users find what was suppressed, not impose new values.

## Visual Standards
Each recovery domain has a designated color:
- Understanding C-PTSD: Deep Blue (#1B3A5C)
- Identity: Teal (#0D7377)
- Inner Child: Warm Amber (#B8860B)
- Narcissistic Abuse: Deep Purple (#5B2C6F)
- Grief & Loss: Slate Blue (#607D8B)
- Body & Nervous System: Forest Green (#2E7D32)
- Boundaries & Safety: Crimson (#C0392B)
- Emotional Regulation: Warm Coral (#E07C5A)
- Attachment: Rose (#C4535B)
- Self-Worth: Gold (#C5952B)
- Cognitive: Teal (#008080)
- Recovery Plan: Amber (#D4920B)

## Guide Update Indicators (Mandatory)
When any guide is updated, ALL changes must be visually marked:
1. **Gold badge** (`<span class="update-badge">New/Updated YYYY-MM-DD</span>`) on changed headings
2. **Gold stripe** (`recently-updated` class) on changed cards
3. **Changelog footer** (`<div class="changelog">`) above footer with Date | Section | Change table

## Planning & Reference
- Phase loading guide: `workflow/PHASE_LOADING.md`
- Agent index: `workflow/AGENT_INDEX.md`
