# C-PTSD Claude AI Therapist Support Tool

An AI-powered therapeutic support system designed to work **alongside professional therapy** for C-PTSD recovery. Built with Claude Code using specialized agents for trauma-informed interviewing, psychoeducation, and personalized recovery guide production.

## What This Is

A structured recovery support tool that helps C-PTSD survivors:
- **Understand** their trauma patterns and why their brain does what it does
- **Separate** their true identity from the false self built by abuse
- **Process** grief, loss, and complex emotions with guided support
- **Build** boundaries, emotional regulation, and self-compassion
- **Plan** a phased recovery path coordinated with their therapist
- **Track** progress and normalize the non-linear nature of healing

## What This Is NOT

- **Not therapy.** This is a support tool designed to complement work with a licensed psychologist/therapist.
- **Not crisis intervention.** For emergencies: 988 Suicide & Crisis Lifeline or text HOME to 741741.
- **Not a diagnosis tool.** It provides psychoeducation, not clinical assessment.

## Who It's For

Adults recovering from complex trauma, particularly:
- Survivors of narcissistic parental abuse
- Those processing parental loss (including suicide)
- People rebuilding identity after prolonged relational trauma
- Those working with a therapist who want structured support between sessions

## System Architecture

- **25 specialized AI agents** organized into orchestration, interview, analysis, planning, production, and tracking layers
- **12 recovery guides** covering every major domain of C-PTSD recovery
- **Trauma-informed interviewing** with continuous safety monitoring
- **Phase-based context loading** for efficient token usage
- **HTML guide production** using pre-built CSS templates (never LLM-generated CSS)
- **Neurodivergent support** built in as a core feature (ADHD/autism common comorbidity)

## Quick Start

1. Clone this repo
2. Start a Claude Code session in the project directory
3. The system will guide you through safety setup and intake

## Recovery Guide Structure

| # | Guide | Domain |
|---|-------|--------|
| 01 | Understanding Your C-PTSD | Psychoeducation |
| 02 | The False Self vs. True Self | Identity |
| 03 | Inner Child & Reparenting | Inner Child |
| 04 | Narcissistic Abuse Recovery | Abuse Recovery |
| 05 | Grief & Loss Processing | Grief |
| 06 | Body & Nervous System | Somatic |
| 07 | Boundaries & Safety | Boundaries |
| 08 | Emotional Regulation | Regulation |
| 09 | Attachment & Relationships | Attachment |
| 10 | Self-Worth & Compassion | Self-Worth |
| 11 | Cognitive Restructuring | Cognition |
| 12 | Recovery Action Plan & Vision | Planning |

## Guide Assembly

Guides are assembled from LLM-generated content fragments + pre-built CSS:

```bash
bash workflow/templates/assemble.sh <guide-number> <content-file>
# Example:
bash workflow/templates/assemble.sh 01 content.html
```

## Project Structure

```
workflow/           # System architecture (agents, templates, protocols)
├── skills/         # 25 agent SKILL.md definitions
├── templates/      # CSS templates and assembly script
├── CLAUDE.md       # Full system instructions
├── AGENT_INDEX.md  # Agent registry
└── PHASE_LOADING.md # Token budget per phase

user_content/       # User's personal outputs (gitignored)
├── context/        # Profile, sessions, transcripts
├── guides/         # Generated HTML recovery guides
└── archive/        # Previous guide versions
```

## Safety

This system includes multiple safety layers:
- Crisis resource provision (988, Crisis Text Line)
- Window of tolerance monitoring during sessions
- Grounding interventions when distress rises
- Continuous reminders to coordinate with professional therapist
- Never pushes past what user is ready to process
- Regression normalization (setbacks are data, not failure)

## License

MIT
