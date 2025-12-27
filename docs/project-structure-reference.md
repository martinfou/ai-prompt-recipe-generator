# Project Structure Reference for Multi-Persona Orchestrator

This document shows what a well-structured orchestration project looks like after completing all steps of the orchestration creation process.

## Complete Project Structure

```
prompt-orchestration-generator/                        # Root directory
│
├── orchestration-guide.md                              # Orchestration guide (main orchestrator)
│
├── templates/                                  # Template definitions
│   ├── orchestration-definition-template.md           # Orchestration definition template
│   └── persona-template.md                     # Persona creation template
│
├── docs/                                       # Documentation
│   ├── project-structure-reference.md          # This file
│   ├── documentation-style-guide.md            # Formatting standards for documentation
│   ├── troubleshooting.md                      # Common issues and solutions
│   └── demo-orchestration/                            # Demo orchestration example
│       └── java-and-spring-boot-code-review/   # Complete working example orchestration
│           ├── personas/                       # Persona specifications
│           │   ├── 01-code-quality-reviewer.md
│           │   ├── 02-spring-boot-specialist.md
│           │   ├── 03-orchestration-manager.md
│           │   └── 04-orchestration-analyst.md
│           ├── artifacts/                      # Orchestration artifacts
│           │   ├── orchestration-requirements.md
│           │   ├── orchestration-definition.md
│           │   └── orchestration-analysis-report/     # Analysis reports subfolder
│           ├── orchestration-execution-guide.md       # Execution instructions
│           └── README.md                       # Orchestration documentation
│
├── quality-assurance/                          # Quality assurance resources
│   └── validation-guide.md                     # Validation instructions for orchestrations
│
└── orchestrations/                                    # Generated orchestrations
    └── my-orchestration-name/                         # Orchestration directory (Step 3)
        │
        ├── personas/                           # Persona specifications (Step 4)
        │   ├── 01-first-persona.md             # First persona (numbered starting from 01)
        │   ├── 02-second-persona.md             # Second persona
        │   ├── 03-third-persona.md             # Third persona
        │   └── ...                             # Additional personas as needed
        │
        ├── artifacts/                          # All orchestration artifacts
        │   ├── orchestration-requirements.md           # Initial requirements (moved in Step 3)
        │   ├── orchestration-definition.md            # Structured orchestration definition (moved in Step 3)
        │   └── ...                             # Additional artifact files produced by personas during orchestration execution
        │
        ├── orchestration-execution-guide.md            # Instructions for LLM to execute orchestration (Step 5)
        └── README.md                           # Project documentation (Step 6)
```

## Important Notes

### Persona Numbering
- **Always start at `01`**: Persona files must be numbered sequentially starting from `01`, regardless of orchestration step numbers
- **Sequential numbering**: Each persona gets the next number (01, 02, 03, etc.)
- **Not based on orchestration steps**: Some orchestration steps may not have personas, so persona numbers don't need to match step numbers

### File Naming Conventions
- **Orchestration directory**: Lowercase with hyphens (e.g., "My Orchestration" → `my-orchestration`)
- **Persona files**: `##-persona-slug.md` where `##` is a two-digit number starting at 01, and slug is lowercase with hyphens

### Directory Organization
- **Root level**: Contains the main orchestrator (`orchestration-guide.md`) only
- **templates/**: Contains reusable template definitions for orchestration and persona generation
- **docs/**: Contains documentation and examples
- **orchestrations/**: Contains all generated orchestration directories
- **Orchestration directory**: Contains personas, artifacts folder (with requirements.md, orchestration-definition.md, and other artifacts), orchestration-guide.md, and README.md
- **Personas directory**: Always inside the orchestration directory, never at root level

## Example: Feature Request Acceptance Orchestration

Here's a concrete example based on a feature request orchestration:

```
prompt-orchestration-generator/
│
├── orchestration-guide.md
├── templates/
│   ├── orchestration-definition-template.md
│   └── persona-template.md
├── docs/
│   └── project-structure-reference.md
│
└── orchestrations/
    └── feature-request-acceptance-orchestration-for-prompt-vault/
        ├── personas/
        │   ├── 01-senior-java-programmer.md        # First persona (01)
        │   ├── 02-ux-expert.md                     # Second persona (02)
        │   ├── 03-architect.md                     # Third persona (03)
        │   ├── 04-qa.md                            # Fourth persona (04)
        │   ├── 05-scrum-master.md                  # Fifth persona (05)
        │   └── 06-orchestration-documentation-expert.md   # Sixth persona (06)
        │
        ├── artifacts/                              # All orchestration artifacts
        │   ├── orchestration-requirements.md              # Initial requirements
        │   ├── orchestration-definition.md                # Structured orchestration definition
        │   └── ...                                 # Additional artifact files produced by personas
        │
        ├── orchestration-execution-guide.md
        └── README.md
```

**Note**: Even though the orchestration sequence might have step 1 as "Receive feature request" (without a persona), the personas still start numbering at `01` because they represent the first persona, second persona, etc., not the orchestration step numbers.

## What Each File Contains

### Root Level Files

**orchestration-guide.md**
- Main orchestrator and orchestration guide
- Defines the 6-step orchestration creation process
- References template files in `templates/` directory

### Template Files (`templates/`)

**orchestration-definition-template.md**
- Template defining the structure and questions for orchestration definitions
- Used in Step 2 to generate orchestration-definition.md

**persona-template.md**
- Template defining the CRISPE format for persona creation
- Used in Step 4 to generate persona specifications

### Documentation Files (`docs/`)

**project-structure-reference.md**
- Reference documentation showing the expected project structure
- This file

**documentation-style-guide.md**
- Formatting standards for all documentation in the project
- Defines heading levels, spacing, code blocks, lists, emphasis, and path formatting conventions

**troubleshooting.md**
- Common issues and solutions when generating and executing orchestrations
- Includes solutions for orchestration generation, file location, persona execution, validation errors, and artifact problems

**demo-orchestration/** (subdirectory)
- Contains complete, working example orchestrations for learning and reference
- `java-and-spring-boot-code-review/` - Complete example demonstrating code review use case
  - Shows full orchestration structure with all components
  - Includes all personas fully implemented in CRISPE format
  - Demonstrates artifact generation and management
  - Includes quality assurance and analysis reports

### Quality Assurance Files (`quality-assurance/`)

**validation-guide.md**
- Instructions for validating orchestration definitions and persona files
- Provides checklists and validation processes
- Includes manual validation steps and common error fixes

### Orchestration Directory Files (`orchestrations/<orchestration-name>/`)

**artifacts/requirements.md**
- Initial user requirements and vision
- Created in Step 1 (temporarily at root), moved to `artifacts/` folder in Step 3

**artifacts/orchestration-definition.md**
- Structured orchestration definition
- Contains: name, purpose, personas list, sequence
- Created in Step 2 (temporarily at root), moved to `artifacts/` folder in Step 3

**personas/##-persona-name.md**
- CRISPE format persona specifications
- Front-matter: Persona Name, Orchestration Name, Orchestration Step #, Primary Goal, Inputs, Outputs
- Sections: Context, Role, Instructions, Style, Parameters, Examples
- Created in Step 4
- Outputs (artifacts) generated by personas are stored in the `artifacts/` folder at the same level as `personas/`

**artifacts/**
- Directory containing all orchestration artifacts, including initial orchestration files and artifacts generated by personas
- Contains `requirements.md` and `orchestration-definition.md` (moved here in Step 3)
- Artifact files are created by personas as they execute their steps
- Each persona specifies its output artifacts in its persona file
- Artifacts may include: requirements documents, design mockups, test plans, architecture diagrams, documentation, etc.

**artifacts/orchestration-analysis-report/** (subdirectory, optional)
- Special subdirectory for Orchestrator and Analyst artifacts
- Contains analysis reports, summaries, status dashboards, gap analysis, quality metrics, risk assessments, and recommendations
- Only used by Orchestrator and Analyst personas
- Standard personas write artifacts directly to `artifacts/` folder

**orchestration-guide.md**
- Complete execution instructions for an LLM to run the orchestration
- Written as instructions FOR the LLM (not for humans)
- Contains step-by-step instructions to execute all personas automatically
- References all persona files and their relationships
- Users should ask their LLM to execute this guide, not run personas manually
- Created in Step 5

**README.md**
- Problem statement
- Project description
- Usage instructions
- Created in Step 6

## Best Practices

1. **One orchestration per directory**: Each orchestration gets its own directory
2. **Personas always in orchestration directory**: Never create personas at root level
3. **Artifacts folder at same level as personas**: All artifacts generated by personas must be stored in `artifacts/` folder at the same level as `personas/`
4. **Sequential persona numbering**: Start at 01 and increment
5. **Consistent naming**: Use lowercase with hyphens for directories and file slugs
6. **Complete documentation**: Ensure README.md and orchestration-execution-guide.md are comprehensive
7. **Clear persona relationships**: Each persona should clearly state its inputs and outputs, with outputs going to the `artifacts/` folder

## Creating a New Orchestration

When creating a new orchestration:

1. Run through Steps 1-6 from `orchestration-guide.md`
2. Ensure personas are numbered starting at `01`
3. All orchestration artifacts will be created in `orchestrations/<orchestration-name>/artifacts/`
4. Persona files go in `orchestrations/<orchestration-name>/personas/`
5. All artifacts (including `orchestration-requirements.md` and `orchestration-definition.md`) go in `orchestrations/<orchestration-name>/artifacts/`
6. Verify the structure matches the example above
7. Test the orchestration by asking your LLM to execute the instructions in `orchestration-execution-guide.md`

**Note**: The `orchestration-requirements.md` and `orchestration-definition.md` files are temporarily created at the root during Steps 1-2, then automatically moved to the `artifacts/` folder in Step 3. This keeps the root directory clean and all artifacts organized together in the `artifacts/` folder.

