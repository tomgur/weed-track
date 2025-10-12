# Weed Track - Spec-Driven Development Framework

This is a **Spec-Driven Development (SDD)** framework that provides structured, AI-assisted feature development workflows. The framework guides development through phases: specify → clarify → plan → tasks → implement → analyze.

## Architecture Overview

**Core Workflow**: Feature specifications drive design artifacts which generate executable task lists
- `.github/prompts/` - Workflow command prompts (speckit.specify, speckit.plan, etc.)
- `.specify/templates/` - Document templates for specs, plans, tasks, checklists
- `.specify/scripts/` - PowerShell automation for workflow management
- `.specify/memory/` - Project constitution and governance rules
- `specs/###-feature-name/` - Feature directories with numbered organization

## Essential Development Patterns

### Feature Branch Workflow
- Features follow `###-feature-name` pattern (e.g., `001-user-auth`)
- Each feature gets its own `specs/` directory with design artifacts
- Use `SPECIFY_FEATURE` environment variable for non-git repositories

### Spec-Driven Phases
1. **`/speckit.specify`** - Create feature specification from natural language
2. **`/speckit.clarify`** - Interactive clarification of ambiguous requirements
3. **`/speckit.plan`** - Generate implementation plan and technical artifacts
4. **`/speckit.tasks`** - Create dependency-ordered task breakdown
5. **`/speckit.implement`** - Execute tasks with validation checkpoints
6. **`/speckit.analyze`** - Cross-artifact consistency analysis

### Key Conventions

**User Story Organization**: Features organized by independently testable user stories with priorities (P1, P2, P3)
```markdown
### User Story 1 - [Title] (Priority: P1) 🎯 MVP
**Independent Test**: Can be fully tested by [specific action] and delivers [specific value]
```

**Task Execution**: Tasks grouped by user story phases for independent implementation
- `[P]` marker indicates parallelizable tasks (different files)
- Sequential execution required for same-file modifications
- Phase gates prevent user story work before foundational setup

**Constitution-Based Development**: `.specify/memory/constitution.md` defines non-negotiable project principles
- Constitution violations are CRITICAL errors in analysis
- Principles guide technical decisions and quality gates

## Critical Workflows

### Creating New Features
```bash
# Framework handles branch creation and spec scaffolding
/speckit.specify "User can track cannabis plants through growth cycle"
```

### Template-Driven Generation
- All artifacts use templates in `.specify/templates/`
- Templates contain `[PLACEHOLDER]` tokens replaced during generation
- Agent context files auto-update with tech stack changes

### Multi-Agent Support
```powershell
# Update agent context for current tech stack
.specify/scripts/powershell/update-agent-context.ps1 -AgentType copilot
```

### Quality Validation
- Checklists validate requirement quality ("unit tests for English")
- Constitution compliance checked at design phase
- Cross-artifact consistency analysis before implementation

## VS Code Integration

**Prompt File Recommendations**: Framework auto-recommends relevant prompt files based on workflow phase
```json
"chat.promptFilesRecommendations": {
    "speckit.constitution": true,
    "speckit.specify": true,
    "speckit.plan": true
}
```

**Script Auto-Approval**: PowerShell automation scripts trusted for workflow execution
```json
"chat.tools.terminal.autoApprove": {
    ".specify/scripts/bash/": true,
    ".specify/scripts/ps/": true
}
```

## Implementation Guidelines

**Requirements Before Code**: Always start with clear, testable requirements before any implementation
- Use specification templates to capture business value first
- Validate requirements quality with generated checklists
- Resolve ambiguities through structured clarification process

**Phase-Gate Execution**: Complete each workflow phase before advancing
- Specify → Clarify → Plan → Tasks → Implement
- Constitution gates prevent violations from proceeding
- Quality checklists validate artifact completeness

**Technology-Agnostic Design**: Specifications focus on user value, not implementation details
- No tech stack decisions in specification phase
- Architecture decisions captured in plan phase with rationale
- Implementation details confined to task execution phase

---

**Last Updated**: 2025-01-07 | **Framework Version**: Development | **Target**: AI coding agent productivity