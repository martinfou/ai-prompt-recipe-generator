# Multi-Persona Orchestration Naming Convention Proposal

## Project Overview
**Project Name**: Multi-Persona Orchestrator (or descriptive name TBD)  
**Theme**: Multi-Persona Prompting Orchestration System - A system for generating and orchestrating multiple AI personas working sequentially to accomplish complex tasks.

**Core Concept**: A **Multi-Persona Prompting Orchestration System** that generates structured workflows where multiple specialized AI personas collaborate sequentially, with built-in coordination and quality assurance.

## Core Concept Mapping

### Primary Terminology

| Current Term | Proposed Term | Rationale |
|-------------|---------------|-----------|
| **Recipe** | **Orchestration** or **Workflow** | The overall multi-persona system/workflow |
| **Persona** | **Persona** | Keep standard prompt engineering term |
| **Sequence/Steps** | **Sequence** or **Workflow Steps** | Keep standard terminology for ordered execution |
| **Artifacts** | **Artifacts** | Keep well-known IT term (already confirmed) |
| **Recipe Manager** | **Orchestrator** or **Coordinator** | Coordinates multiple personas, tracks progress |
| **Recipe Analyst** | **Analyst** | Analyzes artifacts, identifies gaps (keep standard term) |
| **Execution Guide** | **Orchestration Guide** or **Execution Guide** | Instructions for executing the orchestration |
| **Requirements** | **Requirements** or **Workflow Plan** | Initial requirements/plan |
| **Definition** | **Orchestration Definition** or **Workflow Definition** | Structured definition of the orchestration |

## Detailed Naming Conventions

### 1. Directory Structure

```
multi-persona-orchestrator/          # Project root (renamed from ai-prompt-recipe-generator)
├── orchestration-guide.md            # Main orchestrator (was recipe-guide.md)
├── templates/
│   ├── orchestration-definition-template.md    # Template for orchestration definitions
│   └── persona-template.md                    # Template for persona specifications
├── docs/
│   └── demo-orchestration/           # Demo examples (was demo-recipe)
│       └── <orchestration-name>/
│           ├── personas/            # Persona specifications
│           │   ├── 01-<persona-name>.md
│           │   └── ...
│           ├── artifacts/           # All outputs (keeping well-known IT term)
│           │   ├── orchestration-definition.md
│           │   ├── requirements.md  # Was recipe-requirements.md
│           │   ├── orchestration-analysis-report/  # Orchestrator & Analyst outputs
│           │   └── ...              # Additional artifacts from personas
│           ├── orchestration-guide.md  # Execution instructions (was recipe-execution-guide.md)
│           └── README.md
└── orchestrations/                   # Generated orchestrations (was recipes/)
    └── <orchestration-name>/
        ├── personas/
        ├── artifacts/
        ├── orchestration-guide.md
        └── README.md
```

### 2. File Naming

| Current | Proposed | Notes |
|---------|----------|-------|
| `recipe-guide.md` | `orchestration-guide.md` | Main orchestrator |
| `recipe-definition-template.md` | `orchestration-definition-template.md` | Template for orchestration definitions |
| `persona-template.md` | `persona-template.md` | Keep standard term |
| `recipe-requirements.md` | `requirements.md` or `workflow-plan.md` | Initial requirements/plan |
| `recipe-definition.md` | `orchestration-definition.md` | Structured orchestration definition |
| `recipe-execution-guide.md` | `orchestration-guide.md` | Execution instructions |
| `personas/` directory | `personas/` directory | Keep standard term |
| `artifacts/` directory | `artifacts/` directory | Keep well-known IT term |
| `recipe-analysis-report/` | `orchestration-analysis-report/` | Orchestrator & Analyst outputs |

### 3. Terminology in Content

#### Persona → Persona ✅ (Keep Standard Term)
- Keep "Persona" - it's the established prompt engineering term
- `01-code-quality-reviewer.md` → `01-code-quality-reviewer.md` (no change needed)
- "Code Quality Reviewer Persona" or just "Code Quality Reviewer"

#### Sequence/Steps → Sequence/Workflow Steps ✅ (Keep Standard Terms)
- Keep "Sequence" or "Workflow Steps" - standard terminology
- "Step 1" → "Step 1" or "Workflow Step 1"
- "Execute step 3" → "Execute Step 3" or "Execute Workflow Step 3"
- "Sequence of steps" → "Workflow Sequence" or "Persona Sequence"

#### Artifacts → Artifacts ✅ (Keep Standard Term)
- "Generate artifact" → "Generate artifact" (keep standard IT terminology)
- "Output artifact" → "Output artifact" (keep standard IT terminology)
- `artifacts/code-review.md` → `artifacts/code-review.md` (no change)

### 4. Special Roles

| Current | Proposed | Description |
|---------|----------|-------------|
| Recipe Manager | **Orchestrator** | Coordinates multiple personas, tracks progress, creates summary reports |
| Recipe Analyst | **Analyst** | Analyzes artifact quality, identifies gaps, creates quality metrics |

**Alternative names**:
- Orchestrator → **Coordinator** (simpler, clearer)
- Analyst → Keep as **Analyst** (standard term)

### 5. Process Terminology

| Current Phrase | Proposed Phrase |
|----------------|-----------------|
| "Execute recipe" | "Execute orchestration" or "Run workflow" |
| "Recipe execution" | "Orchestration execution" or "Workflow execution" |
| "Recipe step" | "Workflow step" or "Orchestration step" |
| "Persona executes step" | "Persona executes step" or "Persona performs task" |
| "Sequence of steps" | "Workflow sequence" or "Persona sequence" |
| "Generate artifacts" | "Generate artifacts" (keep standard IT terminology) |
| "Artifact dependencies" | "Artifact dependencies" (keep standard IT terminology) |
| "Recipe completion" | "Orchestration completion" or "Workflow completion" |

### 6. Documentation Terms

| Current | Proposed |
|---------|----------|
| "Recipe Generator" | "Multi-Persona Orchestrator" or "Orchestration Generator" |
| "Multi-persona recipe" | "Multi-persona orchestration" or "Multi-persona workflow" |
| "Recipe system" | "Orchestration system" or "Workflow system" |
| "Recipe definition" | "Orchestration definition" or "Workflow definition" |
| "Recipe requirements" | "Requirements" or "Workflow plan" |
| "Persona" | **Persona** (keep standard prompt engineering term) |
| "Sequence" | **Sequence** or **Workflow Sequence** (keep standard term) |

## Project Positioning

### Description
This **Multi-Persona Prompting Orchestration System**:
- Generates structured workflows with multiple specialized AI personas
- Orchestrates sequential execution of personas
- Manages dependencies and artifacts between personas
- Provides built-in coordination (Orchestrator) and quality assurance (Analyst)

### Key Features
- **Multi-Persona Prompting**: Uses multiple specialized personas working collaboratively
- **Orchestration**: Coordinates sequential execution with dependency management
- **Artifact Management**: Tracks outputs and dependencies between personas
- **Quality Assurance**: Built-in Orchestrator and Analyst personas

## Questions for Decision

1. **Orchestration vs Workflow**: Which term do you prefer?
   - **Orchestration** (emphasizes coordination, more technical)
   - **Workflow** (more familiar, business-friendly)

2. **Orchestrator vs Coordinator**: For manager role?
   - **Orchestrator** (emphasizes coordination of multiple personas)
   - **Coordinator** (simpler, clearer)

3. **Requirements vs Workflow Plan**: For requirements file?
   - **Requirements** (standard, clear)
   - **Workflow Plan** (emphasizes planning aspect)

4. **Project Name**: What should we call it?
   - **Multi-Persona Orchestrator** (descriptive)
   - **PersonaFlow** (descriptive alternative)
   - **Orchestration Generator** (descriptive)
   - **Multi-Persona Prompting System** (descriptive)

5. **Sequence vs Workflow Steps**: For ordered steps?
   - **Sequence** (standard, technical)
   - **Workflow Steps** (more descriptive)

## Recommended Default Choices

Based on prompt engineering standards and clarity:

1. ✅ **Orchestration** (not Workflow) - aligns with "orchestration system" terminology
2. ✅ **Orchestrator** (not Coordinator) - emphasizes coordination of multiple personas
3. ✅ **Requirements** (not Workflow Plan) - standard, clear term
4. ✅ **Multi-Persona Orchestrator** (descriptive project name)
5. ✅ **Sequence** (not Workflow Steps) - standard technical term
6. ✅ **Persona** (keep) - standard prompt engineering term
7. ✅ **Artifacts** (keep) - well-known IT concept
8. ✅ **Analyst** (keep) - standard term

## Implementation Priority

### Phase 1: Core Terminology (Must Change)
- Recipe → Orchestration
- Persona → Persona (keep standard term)
- Sequence/Steps → Sequence (keep standard term)
- Artifacts → Artifacts (keep well-known IT term)
- Recipe Manager → Orchestrator
- Recipe Analyst → Analyst (keep standard term)
- Directory names (`recipes/` → `orchestrations/`, `personas/` → `personas/` - no change, `artifacts/` → `artifacts/` - no change)

### Phase 2: File Names (Must Change)
- All files containing "recipe" → "orchestration"
- `persona-template.md` → `persona-template.md` (no change - keep standard term)
- `recipe-execution-guide.md` → `orchestration-guide.md`
- `recipe-requirements.md` → `requirements.md`
- `recipe-definition.md` → `orchestration-definition.md`

### Phase 3: Content Updates (Must Change)
- All documentation content
- All template content
- All examples and demos
- All comments and inline documentation
- Update to use "multi-persona prompting orchestration" terminology

### Phase 4: Documentation Enhancement (Optional)
- Add references to multi-persona prompting as a prompt engineering technique
- Emphasize orchestration and coordination aspects
- Highlight alignment with prompt engineering best practices

## Final Mapping Summary

| Current Term | Final Term | Notes |
|-------------|------------|-------|
| **Recipe** | **Orchestration** | The overall multi-persona system |
| **Persona** | **Persona** | Keep standard prompt engineering term |
| **Sequence** | **Sequence** | Keep standard technical term |
| **Artifacts** | **Artifacts** | Keep well-known IT term |
| **Recipe Manager** | **Orchestrator** | Coordinates multiple personas |
| **Recipe Analyst** | **Analyst** | Keep standard term |
| **Execution Guide** | **Orchestration Guide** | Instructions for execution |
| **Requirements** | **Requirements** | Keep standard term |
| **Definition** | **Orchestration Definition** | Structured definition |

## Project Description Template

This **Multi-Persona Prompting Orchestration System** generates structured workflows where multiple specialized AI personas collaborate sequentially to accomplish complex tasks. Each orchestration includes:

- **Multiple Personas**: Specialized roles with distinct expertise
- **Sequential Execution**: Ordered workflow with dependency management
- **Artifact Management**: Tracks outputs and dependencies between personas
- **Built-in Coordination**: Orchestrator persona tracks progress and creates summaries
- **Quality Assurance**: Analyst persona performs gap analysis and quality metrics

This system automates the creation of multi-persona prompting workflows, ensuring consistency, completeness, and quality in complex AI-assisted tasks.
