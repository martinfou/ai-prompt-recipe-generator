# Project Structure Reference for Prompt Recipe Generator

This document shows what a well-structured recipe project looks like after completing all steps of the recipe creation process.

## Complete Project Structure

```
prompt-recipe-generator/                        # Root directory
│
├── recipe-guide.md                              # Recipe guide (main orchestrator)
│
├── templates/                                  # Template definitions
│   ├── recipe-definition-template.md           # Recipe definition template
│   └── persona-template.md                     # Persona creation template
│
├── docs/                                       # Documentation
│   ├── project-structure-reference.md          # This file
│   ├── documentation-style-guide.md            # Formatting standards for documentation
│   ├── troubleshooting.md                      # Common issues and solutions
│   └── demo-recipe/                            # Demo recipe example
│       └── java-and-spring-boot-code-review/   # Complete working example recipe
│           ├── personas/                       # Persona specifications
│           │   ├── 01-code-quality-reviewer.md
│           │   ├── 02-spring-boot-specialist.md
│           │   ├── 03-recipe-manager.md
│           │   └── 04-recipe-analyst.md
│           ├── artifacts/                      # Recipe artifacts
│           │   ├── recipe-requirements.md
│           │   ├── recipe-definition.md
│           │   └── recipe-analysis-report/     # Analysis reports subfolder
│           ├── recipe-execution-guide.md       # Execution instructions
│           └── README.md                       # Recipe documentation
│
├── quality-assurance/                          # Quality assurance resources
│   └── validation-guide.md                     # Validation instructions for recipes
│
└── recipes/                                    # Generated recipes
    └── my-recipe-name/                         # Recipe directory (Step 3)
        │
        ├── personas/                           # Persona specifications (Step 4)
        │   ├── 01-first-persona.md             # First persona (numbered starting from 01)
        │   ├── 02-second-persona.md             # Second persona
        │   ├── 03-third-persona.md             # Third persona
        │   └── ...                             # Additional personas as needed
        │
        ├── artifacts/                          # All recipe artifacts
        │   ├── recipe-requirements.md           # Initial requirements (moved in Step 3)
        │   ├── recipe-definition.md            # Structured recipe definition (moved in Step 3)
        │   └── ...                             # Additional artifact files produced by personas during recipe execution
        │
        ├── recipe-execution-guide.md            # Instructions for LLM to execute recipe (Step 5)
        └── README.md                           # Project documentation (Step 6)
```

## Important Notes

### Persona Numbering
- **Always start at `01`**: Persona files must be numbered sequentially starting from `01`, regardless of recipe step numbers
- **Sequential numbering**: Each persona gets the next number (01, 02, 03, etc.)
- **Not based on recipe steps**: Some recipe steps may not have personas, so persona numbers don't need to match step numbers

### File Naming Conventions
- **Recipe directory**: Lowercase with hyphens (e.g., "My Recipe" → `my-recipe`)
- **Persona files**: `##-persona-slug.md` where `##` is a two-digit number starting at 01, and slug is lowercase with hyphens

### Directory Organization
- **Root level**: Contains the main orchestrator (`recipe-guide.md`) only
- **templates/**: Contains reusable template definitions for recipe and persona generation
- **docs/**: Contains documentation and examples
- **recipes/**: Contains all generated recipe directories
- **Recipe directory**: Contains personas, artifacts folder (with recipe-requirements.md, recipe-definition.md, and other artifacts), recipe-execution-guide.md, and README.md
- **Personas directory**: Always inside the recipe directory, never at root level

## Example: Feature Request Acceptance Recipe

Here's a concrete example based on a feature request recipe:

```
prompt-recipe-generator/
│
├── recipe-guide.md
├── templates/
│   ├── recipe-definition-template.md
│   └── persona-template.md
├── docs/
│   └── project-structure-reference.md
│
└── recipes/
    └── feature-request-acceptance-recipe-for-prompt-vault/
        ├── personas/
        │   ├── 01-senior-java-programmer.md        # First persona (01)
        │   ├── 02-ux-expert.md                     # Second persona (02)
        │   ├── 03-architect.md                     # Third persona (03)
        │   ├── 04-qa.md                            # Fourth persona (04)
        │   ├── 05-scrum-master.md                  # Fifth persona (05)
        │   └── 06-recipe-documentation-expert.md   # Sixth persona (06)
        │
        ├── artifacts/                              # All recipe artifacts
        │   ├── recipe-requirements.md              # Initial requirements
        │   ├── recipe-definition.md                # Structured recipe definition
        │   └── ...                                 # Additional artifact files produced by personas
        │
        ├── recipe-execution-guide.md
        └── README.md
```

**Note**: Even though the recipe sequence might have step 1 as "Receive feature request" (without a persona), the personas still start numbering at `01` because they represent the first persona, second persona, etc., not the recipe step numbers.

## What Each File Contains

### Root Level Files

**recipe-guide.md**
- Main orchestrator and recipe guide
- Defines the 6-step recipe creation process
- References template files in `templates/` directory

### Template Files (`templates/`)

**recipe-definition-template.md**
- Template defining the structure and questions for recipe definitions
- Used in Step 2 to generate recipe-definition.md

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
- Common issues and solutions when generating and executing recipes
- Includes solutions for recipe generation, file location, persona execution, validation errors, and artifact problems

**demo-recipe/** (subdirectory)
- Contains complete, working example recipes for learning and reference
- `java-and-spring-boot-code-review/` - Complete example demonstrating code review use case
  - Shows full recipe structure with all components
  - Includes all personas fully implemented in CRISPE format
  - Demonstrates artifact generation and management
  - Includes quality assurance and analysis reports

### Quality Assurance Files (`quality-assurance/`)

**validation-guide.md**
- Instructions for validating recipe definitions and persona files
- Provides checklists and validation processes
- Includes manual validation steps and common error fixes

### Recipe Directory Files (`recipes/<recipe-name>/`)

**artifacts/recipe-requirements.md**
- Initial user requirements and vision
- Created in Step 1 (temporarily at root), moved to `artifacts/` folder in Step 3

**artifacts/recipe-definition.md**
- Structured recipe definition
- Contains: name, purpose, personas list, sequence
- Created in Step 2 (temporarily at root), moved to `artifacts/` folder in Step 3

**personas/##-persona-name.md**
- CRISPE format persona specifications
- Front-matter: Persona Name, Recipe Name, Recipe Step #, Primary Goal, Inputs, Outputs
- Sections: Context, Role, Instructions, Style, Parameters, Examples
- Created in Step 4
- Outputs (artifacts) generated by personas are stored in the `artifacts/` folder at the same level as `personas/`

**artifacts/**
- Directory containing all recipe artifacts, including initial recipe files and artifacts generated by personas
- Contains `recipe-requirements.md` and `recipe-definition.md` (moved here in Step 3)
- Artifact files are created by personas as they execute their steps
- Each persona specifies its output artifacts in its persona file
- Artifacts may include: requirements documents, design mockups, test plans, architecture diagrams, documentation, etc.

**artifacts/recipe-analysis-report/** (subdirectory, optional)
- Special subdirectory for Recipe Manager and Recipe Analyst artifacts
- Contains analysis reports, summaries, status dashboards, gap analysis, quality metrics, risk assessments, and recommendations
- Only used by Recipe Manager and Recipe Analyst personas
- Standard personas write artifacts directly to `artifacts/` folder

**recipe-execution-guide.md**
- Complete execution instructions for an LLM to run the recipe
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

1. **One recipe per directory**: Each recipe gets its own directory
2. **Personas always in recipe directory**: Never create personas at root level
3. **Artifacts folder at same level as personas**: All artifacts generated by personas must be stored in `artifacts/` folder at the same level as `personas/`
4. **Sequential persona numbering**: Start at 01 and increment
5. **Consistent naming**: Use lowercase with hyphens for directories and file slugs
6. **Complete documentation**: Ensure README.md and recipe-execution-guide.md are comprehensive
7. **Clear persona relationships**: Each persona should clearly state its inputs and outputs, with outputs going to the `artifacts/` folder

## Creating a New Recipe

When creating a new recipe:

1. Run through Steps 1-6 from `recipe-guide.md`
2. Ensure personas are numbered starting at `01`
3. All recipe artifacts will be created in `recipes/<recipe-name>/artifacts/`
4. Persona files go in `recipes/<recipe-name>/personas/`
5. All artifacts (including `recipe-requirements.md` and `recipe-definition.md`) go in `recipes/<recipe-name>/artifacts/`
6. Verify the structure matches the example above
7. Test the recipe by asking your LLM to execute the instructions in `recipe-execution-guide.md`

**Note**: The `recipe-requirements.md` and `recipe-definition.md` files are temporarily created at the root during Steps 1-2, then automatically moved to the `artifacts/` folder in Step 3. This keeps the root directory clean and all artifacts organized together in the `artifacts/` folder.

