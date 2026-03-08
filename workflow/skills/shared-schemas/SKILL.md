---
name: shared-schemas
description: Single source of truth for all data schemas used across the life coaching system
author: lifecoach-team
version: 1.1.0
tags: [schemas, reference, data-structures, shared]
---

# Shared Schemas Reference

Single source of truth for all data schemas. Agents reference this file instead of defining their own schemas. For detailed behavioral documentation, see the source skill files linked under each schema.

---

## 1. Neurodivergent Profile Schema (v1.0)

**Used by**: All specialists, Master Coach, Adaptive Question Router, Session Memory Manager, Document Producer
**Full documentation**: `interview-protocols/SKILL.md` Section 5, `session-memory-manager/SKILL.md` Known Facts Registry

```yaml
neurodivergent_profile:
  adhd: true | false | suspected
  autism: true | false | suspected
  diagnosed: true | false
  medication:
    type: string          # e.g. "Adderall XR"
    dose: string          # e.g. "20mg"
    effectiveness_rating: 1-10
  primary_impacts: [string]           # self-identified daily life impacts
  strengths: [string]                 # neurodivergent strengths
  sensory_sensitivities: [string]     # noise, light, textures, crowds, food textures
  executive_function_challenges: [string]
  working_routines_that_work: [string] # routines successfully maintained
  coping_strategies: [string]
  masking_level: low | moderate | high
  social_energy_budget: string        # free-text self-description
  special_interests: [string]
  processing_style: string            # e.g. "needs written over verbal", "needs extra time"
```

**Completeness tagging**: Each field uses standard completeness tags (`full`, `partial`, `approximate`, `missing`). Passed to EVERY specialist as high-priority context.

---

## 2. Known Facts Registry Schema (v1.0)

**Used by**: Session Memory Manager, all specialists (via context packets), Adaptive Question Router
**Full documentation**: `session-memory-manager/SKILL.md` Section 2

**Categories**: `personal`, `financial`, `schedule`, `health`, `relationships`, `business`, `lifestyle`, `neurodivergent`, `cross_area`

```yaml
registry_entry:
  fact_id: string         # e.g. "fin_income_w2_salary"
  category: string        # one of the 9 categories above
  subcategory: string     # domain-specific grouping
  value: string           # the fact itself
  confidence: exact | approximate | inferred | contradicted
  source_area: string     # which specialist captured it
  established_at: ISO-8601
  verified: boolean
  notes: string           # optional context
  completeness: full | partial | approximate | missing
  scope: area | cross_area
  do_not_re_ask: boolean  # true for master questions and confirmed returning-user facts
```

**Confidence levels**:
- `exact`: precise figure or definitive statement
- `approximate`: hedged ("about", "roughly")
- `inferred`: derived/calculated from other facts
- `contradicted`: two conflicting data points exist, both recorded

---

## 3. Session State Schema (v1.0)

**Used by**: Session Memory Manager, Master Coach, all specialists (read-only)
**Full documentation**: `session-memory-manager/SKILL.md` Interview State JSON Structure

```yaml
session_state:
  session_id: string
  session_start: ISO-8601
  session_mode: full | single_area | check_in
  user_id: string
  known_facts_registry:
    personal: {}
    financial: {}
    schedule: {}
    health: {}
    relationships: {}
    business: {}
    lifestyle: {}
    neurodivergent: {}
    cross_area: {}
  areas:
    <area_name>:                        # lifestyle, business, health_fitness, financial, relationships, mindset
      status: pending | in_progress | completed
      started_at: ISO-8601 | null
      completed_at: ISO-8601 | null
      dimensions_covered: [string]
      satisfaction_scores: {dimension: 1-10}
      key_decisions: [string]
      contradictions: [string]
      homework_items: [string]          # references to homework item IDs
      energy_level_at_completion: high | medium | low | null
      compressed_summary: string | null
  cross_area_contradictions:
    - id: string
      area_1: string
      area_2: string
      description: string
      resolution_status: unresolved | resolved | partially_resolved
      flagged_for: [string]
  homework_list:
    - item_id: string
      description: string
      flagged_by: string
      priority: critical | high | medium | low
      category: string
      needed_by: [string]
      deadline_suggestion: string
      status: pending | completed | deferred
      notes: string
  session_metrics:
    total_facts_captured: integer
    total_questions_asked: integer
    questions_skipped_via_dedup: integer
    estimated_tokens_saved: integer
    areas_completed: integer
    areas_remaining: integer
    estimated_time_remaining: string
    user_energy_trend: string
```

---

## 4. Interview State Schema (v1.0)

**Used by**: Session Memory Manager, Adaptive Question Router, specialists
**Full documentation**: `session-memory-manager/SKILL.md` Sections 1-5

```yaml
area_interview_state:
  area: string
  status: pending | in_progress | completed
  started_at: ISO-8601 | null
  completed_at: ISO-8601 | null
  dimensions_covered: [string]
  dimensions_remaining: [string]
  current_dimension: string | null
  current_question_index: integer | null
  satisfaction_scores:
    <dimension>: 1-10
  key_decisions: [string]
  contradictions: [string]
  homework_items: [string]
  flags: [string]                     # [FLAG: contradiction], [FLAG: partner-assumption], etc.
  energy_level_at_completion: high | medium | low | null
  compressed_summary: string | null

context_packet:
  specialist: string
  generated_at: ISO-8601
  relevant_known_facts:
    <category>: [string]              # compressed fact summaries
  cross_area_implications: [string]
  open_questions_from_other_areas: [string]
  flags_and_contradictions: [string]
  satisfaction_scores_so_far: {area_dimension: 1-10}
  do_not_re_ask: [string]
```

---

## 5. Active vs Archive State Schema (v1.0)

**Used by**: Session Memory Manager, all specialists (active only), synthesis agents (archive on demand)
**Full documentation**: `session-memory-manager/SKILL.md` Active/Archive State Split

```yaml
active_state:                          # ~2000-3000 tokens max, kept in context
  session_id: string
  current_area: string
  current_area_facts: {}               # facts being captured now
  current_area_satisfaction_scores: {}
  user_energy_level: high | medium | low
  neurodivergent_profile: {}           # full profile, always in active state
  top_cross_area_alerts: [string]      # max 5, most recent or highest priority
  master_questions_answers: {}

archive_state:                         # saved to disk after each area completes
  completed_area_interviews: {}        # full interview data per completed area
  all_satisfaction_scores: {}          # across all completed areas
  full_contradiction_log: [{}]
  full_intelligence_log: [{}]

compression_targets:
  personal_fact: 20 tokens max         # "M49, Charlotte NC, wife + daughter(7)"
  satisfaction_score: 5 tokens max     # "health_training: 7/10"
  contradiction: 50 tokens max         # one-line summary with resolution status
  decision: 30 tokens max              # "Staying in Charlotte, prioritizes home gym"
```

---

## 6. Question Scoring Schema (v1.0)

**Used by**: Adaptive Question Router, Session Memory Manager (skip lists)
**Full documentation**: `adaptive-question-router/SKILL.md` Section 1

```yaml
question_score:
  standard_weights:
    information_value: 0.35            # how much does this improve the plan?
    uniqueness: 0.25                   # is this already known? (1 - overlap_with_known_facts)
    energy_cost: 0.20                  # cognitive/emotional demand (inverted: 10 - cost)
    dependency: 0.20                   # how many downstream areas need this?
  nd_weights:                          # when neurodivergent_profile is present
    information_value: 0.30
    uniqueness: 0.20
    energy_cost: 0.175
    dependency: 0.175
    nd_relevance: 0.15                 # exec function, sensory, routine, medication, masking

formula_standard: >
  score = (info_value * 0.35) + (uniqueness * 0.25)
        + ((10 - energy_cost) * 0.20) + (dependency * 0.20)

formula_nd: >
  score = (info_value * 0.30) + (uniqueness * 0.20)
        + ((10 - energy_cost) * 0.175) + (dependency * 0.175)
        + (nd_relevance * 0.15)

final_score: >
  final = selection_score * energy_multiplier * time_multiplier * redundancy_multiplier

multipliers:
  energy:
    high: 1.0
    medium: 0.85
    low: 0.6
  time_remaining:
    above_75pct: 1.0
    50_to_75pct: 0.9
    25_to_50pct: 0.7
    below_25pct: 0.5
  redundancy:
    unknown: 1.0
    partially_known: 0.6
    fully_known: 0.0

thresholds:
  ask_immediately: 7.0+
  ask_if_time_permits: 5.0-6.9
  ask_if_engaged: 4.0-4.9
  skip: below 4.0
  final_score_minimum: 3.5            # after all multipliers
  t1_floor: 5.0                       # T1 questions never drop below this

each_factor_range: 1-10
```

---

## 7. Tier System Schema (v1.0)

**Used by**: Adaptive Question Router, all specialists, Master Coach
**Full documentation**: `adaptive-question-router/SKILL.md` Section 2, `master-coach/SKILL.md` Question Tiering System

```yaml
tiers:
  T1_must_ask:
    description: Essential for plan. Critical gaps without answers.
    rule: Always ask regardless of time or energy.
    floor_score: 5.0
  T2_should_ask:
    description: Significantly improves plan quality and personalization.
    rule: Ask when user has good energy. Skip if time tight, flag for follow-up.
  T3_could_ask:
    description: Expert-level nuance and edge cases. Often conditional.
    rule: Ask when user is engaged and curious, or earlier answers reveal complexity.

promotion_rules:
  T2_to_T1: dependency_score >= 8      # multiple downstream areas need the answer
  T3_to_T2_engagement: energy == high AND user_volunteering_detail
  T3_to_T2_complexity: T1_answer_reveals_complexity_making_T3_important
  conditional_to_active: trigger_condition_met

demotion_rules:
  T2_to_skip: energy == low AND info_value < 6 AND no_downstream_flag
  T3_to_skip: time_remaining < 60pct_of_area_budget
  any_to_homework: user_says_idk_or_needs_to_look_up
  T2_to_T3: 80pct_of_target_info_already_in_registry

note: Promotions and demotions are NOT permanent. Conditions can reverse.
```

---

## 8. Cross-Area Tension Schema (v1.0)

**Used by**: Cross-Area Intelligence, Master Coach, Pattern Analyst
**Full documentation**: `cross-area-intelligence/SKILL.md` Section 6

```yaml
tension_scoring:
  severity_scale:                      # impact of the tension
    1: Minor preference tension
    2: Noticeable friction
    3: Significant conflict
    4: Serious incompatibility
    5: Mathematically impossible
  resolution_difficulty_scale:
    1: Easy -- slight adjustment fixes it
    2: Moderate -- requires conscious trade-off
    3: Hard -- requires major adjustment to one area
    4: Very hard -- requires fundamental rethinking
    5: Cannot be resolved without abandoning a goal
  priority_score: severity * resolution_difficulty   # range 1-25
  priority_bands:
    1_to_6: Note it, address during optimization
    7_to_12: Discuss explicitly during synthesis, needs a plan
    13_to_18: Major planning challenge, likely requires goal modification
    19_to_25: Critical blocker -- must be resolved before plan proceeds

contradiction_categories:
  critical:                            # address immediately, cannot coexist
    - time_math_impossible             # committed hours > 168/week
    - money_math_impossible            # spending > income in best case
    - direct_goal_conflicts            # mutually exclusive goals
  moderate:                            # explore and resolve
    - priorities_misaligned            # stated priority != resource allocation
    - values_tension                   # core values conflict between areas
    - identity_inconsistency           # self-description contradicts goals
  minor:                               # note for optimization
    - preference_tensions              # wants that pull different directions
    - optimization_tradeoffs           # two good things competing for same resource

intelligence_log_limits:
  active_log: 500 tokens max           # kept in context
    top_recent_alerts: 5
    top_priority_contradictions: 3
    top_synergies: 3
  archive_log: on disk                 # full log, loaded during synthesis only
  rotation: compress oldest to one-line when active exceeds 500 tokens
```

---

## 9. Satisfaction Score Schema (v1.0)

**Used by**: All specialists, Master Coach, Session Memory Manager, Progress Engine, Pattern Analyst
**Full documentation**: `master-coach/SKILL.md` Satisfaction Scoring Protocol

```yaml
satisfaction_score:
  scale: 1-10
  collected_on: every "Now" dimension in every area
  prompt: "On a scale of 1-10, how satisfied are you with [dimension] right now?"

  follow_up_by_range:
    1_to_3:
      label: pain_point
      probe: "That's clearly a pain point. What would move this to a 5?"
    4_to_6:
      label: gap
      probe: "What's keeping this from being higher? What would a 7 or 8 look like?"
    7_to_8:
      label: solid
      probe: "That's solid. What's the gap between here and a 10? Is closing that gap a priority?"
    9_to_10:
      label: protect
      probe: "Great -- let's protect this. What could threaten it?"

  uses:
    - gap_identification_across_areas
    - plan_prioritization              # focus on 2s and 3s before optimizing 7s
    - progress_baseline_for_check_ins
    - mismatch_detection               # score 4 but says "fine" = explore gap
    - radar_chart_visualization
  staleness: dynamic                   # always re-ask every session
```

---

## 10. Deliverable Status Schema (v1.0)

**Used by**: Master Coach, Document Producer, all specialists
**Full documentation**: `interview-protocols/SKILL.md` Sections 11-12, `master-coach/SKILL.md` Pre-Production Checklist

```yaml
deliverable_classification:
  mandatory_every_session:
    - per_area_guide                   # one per area interviewed (up to 6)
    - vision_document                  # unified life vision narrative
    - master_action_plan               # cross-area integrated roadmap
    - per_area_atomic_action_plans     # one per area, with specific dates
    - cross_area_weekly_timeline       # with feasibility scoring
    - quick_reference_cards            # one per area
    - learning_resources_compilation   # 3-5 resources per area minimum
    - habit_tracking_setup_guide       # daily/weekly tracking structure
    - contradiction_map                # if contradictions detected

  mandatory_when_health_active:
    - 7_day_personalized_meal_plan
    - nutrition_dos_and_donts
    - daily_nutrition_schedule
    - meal_prep_blueprint_with_shopping_list
    - supplement_protocol              # if applicable
    - 12_week_periodized_training_program
    - dream_physique_roadmap_with_timeline
    - weekly_training_schedule
    - exercise_library_with_form_notes
    - progress_tracking_sheet

  mandatory_when_relationships_active:
    - relationship_growth_roadmap      # 12-week, 3-phase
    - communication_assessment

  conditional_opt_in:                  # requires explicit user consent
    - sexual_alignment_growth_guide
    - solo_sexual_growth_guide
    - partnered_sexual_growth_guide
    - enm_framework                    # only if relationship_structure = ENM/open/poly

  couples_mode:                        # after both partners complete sessions
    - shared_action_plan
    - joint_financial_strategy
    - integrated_relationship_growth_roadmap
    - conversation_guides
    - combined_household_model

quality_standard:
  specific_to_user: true               # never generic templates
  actionable: true                     # specific next steps
  timeline_bound: true                 # dates, not "someday"
```

---

## Pause State Schema (v1.0)

**Used by**: Session Memory Manager, Master Coach
**Full documentation**: `session-memory-manager/SKILL.md` Session Pause & Resume

```yaml
pause_state:
  session_id: string
  session_date: YYYY-MM-DD
  pause_timestamp: ISO-8601
  session_mode: full | single_area | check_in
  current_position:
    flow_step: integer
    flow_step_name: string
    current_area: string
    current_dimension: integer
    current_dimension_name: string
    last_question_asked: string
    questions_remaining_this_dimension: integer
    areas_completed: [string]
    areas_remaining: [string]
  known_facts_registry: {}
  neurodivergent_profile: {}
  partner_context: {}
  master_questions_answers: {}
  satisfaction_scores: {}
  cross_area_alerts: [string]
  contradictions_detected: [{}]
  completed_area_summaries:
    <area>: {}                         # compressed summary per completed area
  active_area_state: {}                # current area's full uncompressed data
  session_metrics:
    total_questions_asked: integer
    total_facts_captured: integer
    elapsed_time_estimate: string
    user_energy_last_check: 1-10
  transcript_file: string              # path to transcript markdown file

storage:
  location: user_content/sessions/
  naming: YYYYMMDD_session-state.json
  retention: last 5 kept, older archived to user_content/archive/sessions/
  staleness_warning: 90 days
```

---

## Staleness Scoring Schema (v1.0)

**Used by**: Session Memory Manager (returning user mode)
**Full documentation**: `session-memory-manager/SKILL.md` Section 6

```yaml
staleness_scoring:
  formula: >
    staleness_score = base_decay(days_since_confirmed)
                      * category_volatility_multiplier
                      + life_event_override
                      + user_flag_override
                      + dependency_chain_bonus
  range: 0.0 (fresh) to 1.0 (stale)
  action_thresholds:
    0.0_to_0.2: SKIP                  # fact is fresh and reliable
    0.2_to_0.5: VERIFY                # quick confirmation needed
    0.5_to_0.8: RE_ASK                # fact is stale, need updated info
    0.8_to_1.0: RE_ASK_PRIORITY       # critically stale or invalidated
    life_event_override: 0.9+         # regardless of time
    user_flag_override: 0.9+          # regardless of time

  category_thresholds:
    stable_365d: [name, dob, family_structure, core_values, education, personality, culture]
    semi_stable_60_90d: [income, recurring_expenses, training_program, relationship_status, job, housing, diet, portfolio, business_model]
    dynamic_14_30d: [weight, satisfaction_scores, business_metrics, habits, mood, short_term_goals, sleep, stress]
    volatile_0d: [daily_schedule, current_stressors, this_week_priorities, blockers, emotional_state, energy_level]
```

---

## Skip List Schema (v1.0)

**Used by**: Session Memory Manager, Adaptive Question Router, specialists
**Full documentation**: `session-memory-manager/SKILL.md` Section 8

```yaml
skip_list_entry:
  question: string
  fact_key: string
  current_value: any
  last_confirmed: ISO-8601
  staleness_score: 0.0-1.0
  reason: string
  verification_prompt: string | null   # only for VERIFY items
  action: SKIP | VERIFY | RE_ASK | ADD

skip_list_summary:
  area: string
  session_date: YYYY-MM-DD
  last_session_date: YYYY-MM-DD
  days_since_last: integer
  life_events_detected: [string]
  total_questions: integer
  skip_count: integer
  verify_count: integer
  re_ask_count: integer
  add_count: integer
  estimated_token_savings: string      # percentage
```

---

## 13. Power Exchange Profile Schema (v1.0)

**Used by**: Power Exchange Coach, Master Coach, Partner/Couples Coordinator, Progress Engine, Cross-Area Intelligence, Relapse/Regression Protocol
**Full documentation**: `power-exchange-coach/SKILL.md`, `partner-couples-coordinator/SKILL.md` Core Function #7

```yaml
power_exchange_profile:
  dynamic_type: hierarchical | egalitarian | fluid | none
  dynamic_label: string                # e.g. "Alpha/Sovereign Submissive"
  roles:
    alpha:
      name: string
      stewardship_domains: [string]    # domains where Alpha holds authority
      accountability_mechanisms: [string]
    sovereign:
      name: string
      independent_domains: [string]    # domains where Sovereign holds autonomous authority
      agency_markers: [string]         # evidence of genuine (not compliant) participation
  authority_tiers:
    daily:                             # routine decisions
      holder: string                   # alpha | sovereign | shared
      examples: [string]
    medium:                            # significant decisions (purchases, schedule changes)
      holder: string
      examples: [string]
      escalation_path: string
    major:                             # life-altering decisions (moves, career, relationship structure)
      holder: string
      examples: [string]
      escalation_path: string
    absolute:                          # non-negotiable boundaries, safety, consent revocation
      holder: string                   # always "both" — either partner can invoke
      examples: [string]
  consent:
    initial_establishment: ISO-8601    # when dynamic was formalized
    last_verified: ISO-8601
    verification_cadence: string       # e.g. "monthly", "quarterly"
    next_scheduled_review: ISO-8601
    revocation_protocol: string        # how either partner exits the dynamic
    freshness_status: fresh | due | overdue  # based on cadence
  creep_review:
    last_review_date: ISO-8601
    indicators:
      decisions_without_input: boolean
      financial_unilateral: boolean
      social_isolation: boolean
      dissent_suppression: boolean
      identity_erosion: boolean
    trend: stable | improving | concerning
    external_validation: string        # therapist, trusted third party
  satisfaction:
    alpha_satisfaction: 1-10
    sovereign_satisfaction: 1-10
    dynamic_health_score: 1-10         # composite
    last_assessed: ISO-8601
  dual_role:
    active: boolean                    # whether Alpha also serves as therapeutic insight-generator
    role_separation_protocol: string
    burnout_indicators: [string]
    therapist_aligned: boolean
```

---

## 14. Trust Repair Profile Schema (v1.0)

**Used by**: Trust Repair Specialist, Master Coach, Partner/Couples Coordinator, Progress Engine, Cross-Area Intelligence, Relapse/Regression Protocol
**Full documentation**: `trust-repair-specialist/SKILL.md`, `partner-couples-coordinator/SKILL.md` Core Function #9

```yaml
trust_repair_profile:
  breach_active: boolean
  breach_type: string                  # e.g. "historical_infidelity_with_trickle_truth"
  breach_discovery_date: ISO-8601
  breach_original_date: ISO-8601       # when original act occurred
  wound_tracks:
    - track_id: string                 # e.g. "original_act", "lying_pattern", "discovery_shock"
      label: string
      description: string
      severity: 1-10
      processing_status: raw | processing | integrated
      triggers: [string]
      body_indicators: [string]        # somatic trust markers
  trust_temperature:
    current_score: 1-10
    partner_perceived_score: 1-10      # what breaching partner thinks the score is
    perception_gap: integer            # absolute difference
    trend: rising | stable | falling | volatile
    last_assessed: ISO-8601
    evidence_anchors: [string]         # what moves the needle (observed behaviors)
  transparency_window:
    status: open | closing | closed
    protocol: string                   # description of current transparency agreement
    devices_included: [string]
    disclosure_complete: boolean
    closure_target_date: ISO-8601 | null
    investigation_vs_trust_tension: string  # notes on balancing verification with trust-building
  milestones:
    - gate_id: string                  # e.g. "gate_1_baseline_consistency"
      label: string
      behavior_requirements: [string]  # what must be demonstrated (not time-based)
      status: locked | in_progress | unlocked
      unlocked_at: ISO-8601 | null
      who_determines_readiness: string # typically the wounded partner
      privileges_unlocked: [string]    # what opens at this gate
      stall_protocol: string           # what happens if stuck at this gate
  enm_readiness_gates:
    gate_active: boolean               # whether ENM is a future goal
    prerequisites:
      trust_temperature_minimum: integer  # e.g. 8
      milestone_gate_minimum: string      # e.g. "gate_4"
      stability_period_months: integer    # e.g. 6
      therapist_sign_off: boolean
      dual_partner_confirmation: boolean
    current_readiness: not_ready | early_stages | approaching | ready
    estimated_timeline: string | null
  ghost_interactions:                  # how trust breach activates sovereignty ghosts
    ghosts_activated: [string]         # e.g. ["baltimore_ghost", "mother_ghost"]
    activation_pattern: string         # description of how breach triggers ghost responses
    firewall_protocol_reference: string # link to sovereignty-firewall-coach framework
```
