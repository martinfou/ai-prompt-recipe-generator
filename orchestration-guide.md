# Multi-Persona Orchestrator - Orchestration Guide

This document outlines the step-by-step process for generating a complete multi-persona orchestration system. Follow these steps sequentially to create all necessary components.

## Overview

The orchestration generator creates a structured workspace containing orchestration definitions, persona specifications, execution instructions, and documentation. Each step builds upon the previous one to produce a complete, executable orchestration system.

**Process Flow**:
1. Collect requirements and propose personas
2. Generate orchestration definition
3. **Validate orchestration definition** (mandatory)
4. **Define artifact organization** (new)
5. Create directory structure and move files
6. Generate persona files
7. **Validate persona files** (optional but recommended)
8. Create execution guide
9. Generate documentation

Validation step 2.5 is mandatory to ensure orchestration quality before proceeding. Step 2.6 allows users to customize how artifacts are organized. Validation step 4.5 is optional but highly recommended to catch errors early.

### Diagram and Design Format Requirements

**Chart/Diagram Format**:
- Use **Mermaid.js** syntax ONLY when designing charts (e.g., flowcharts, sequence diagrams, architecture diagrams)
- Mermaid.js should not be used for UI/UX design mockups or layouts

**UI/UX Design Format**:
- Use **ASCII art/text diagrams** for all UI/UX design specifications, mockups, and layouts
- ASCII should be used for wireframes, page layouts, component structures, and user interface descriptions
- This ensures UI/UX designs are readable in plain text format without requiring rendering

---

## Step 1: Initial Brain Dump Collection

**Objective**: Gather initial requirements from the user.

**Actions**:
1. **Step 1.1 - Orchestration Type Collection**:
   - Prompt the user to describe the type of multi-persona orchestration they want to accomplish.
   - **STOP HERE** and wait for the user's response before proceeding to Step 1.2.
   - Save the user's orchestration description to a file named `requirements.md` in the root directory (this file will be moved to the `artifacts/` folder in Step 3).
   - Analyse the `requirements.md` document and propose improvement to make the requirement easier for an llm to understand the scope of the project..

2. **Step 1.2 - Persona Proposal** (proceed only after receiving the orchestration type from Step 1.1):
   - Based on the orchestration type provided in Step 1.1, propose a numbered list of 10 personas to use to accomplish their goal. Let them know that they can add personas if the ones in the list do not fully address their needs. In the list of 10 personas, you must include TWO default personas:
     - **Orchestrator persona** (coordination focus) that will:
       - Ensure all personas complete their work successfully
       - Track completion status and deadlines
       - Create a short summary report that compiles the main information from each artifact generated
       - Generate a project status dashboard showing overall orchestration progress
       - Coordinate communication between personas
       - **Generate all artifacts in the `orchestration-analysis-report/` folder** (created as a subdirectory within the `artifacts/` folder)
     - **Analyst persona** (analysis focus) that will:
       - Analyze all artifacts and create a comprehensive report that identifies contradictions between artifacts
       - Identify trends and insights across all generated artifacts
       - Perform gap analysis to identify missing elements or unaddressed requirements
       - Create quality metrics and completeness scoring for all artifacts
       - Generate risk assessment reports with mitigation strategies
       - Produce prioritized recommendations with implementation roadmaps
       - **Generate all artifacts in the `orchestration-analysis-report/` folder** (created as a subdirectory within the `artifacts/` folder)
   - Ask the user if they want the personas to ask them 10 yes-or-no questions to help understand the scope of their project.
   - Append the persona list and any additional user responses to the `requirements.md` file in the root directory (this file will be moved to the `artifacts/` folder in Step 3).

**Output**: `requirements.md` - Contains the user's initial requirements and vision (temporarily created at root, moved to `artifacts/` folder in Step 3).

---

## Step 2: Orchestration Definition Generation

**Objective**: Create a structured orchestration definition based on the brain dump.

**Actions**:
1. Read the file `templates/orchestration-definition-template.md` to understand the required questions.
2. Use the content from `requirements.md` to answer the questions in `templates/orchestration-definition-template.md`.
3. Generate a new file named `orchestration-definition.md` containing the structured orchestration definition in the root directory (this file will be moved to the `artifacts/` folder in Step 3).

**Input Files**:
- `requirements.md`
- `templates/orchestration-definition-template.md`

**Output**: `orchestration-definition.md` - Contains the structured orchestration definition with name, purpose, personas, and sequence (temporarily created at root, moved to `artifacts/` folder in Step 3).

---

## Step 2.5: Orchestration Definition Validation

**Objective**: Validate the orchestration definition before proceeding to ensure quality and completeness.

**Actions**:
1. Read the `quality-assurance/validation-guide.md` to understand validation requirements.
2. Use the Quality Assurance Checklist from `templates/orchestration-definition-template.md` to validate the orchestration definition.
3. Check for:
   - Completeness: Orchestration name, purpose, personas, and sequence are all present
   - Consistency: Persona names match between Personas and Sequence sections (case-sensitive)
   - Logic: Sequence steps are in logical dependency order
   - Clarity: Each step is specific and actionable
4. Fix any validation errors found before proceeding to Step 3.

**Input Files**:
- `orchestration-definition.md` (at root, temporary)
- `templates/orchestration-definition-template.md` (for Quality Assurance Checklist)
- `quality-assurance/validation-guide.md` (for validation instructions)

**Output**: Validated `orchestration-definition.md` ready for Step 3.

**Note**: This validation step is mandatory. You must complete validation and fix any errors before proceeding to Step 2.6. Skipping validation may result in errors that are harder to fix later in the process.

---

## Step 2.6: Artifact Organization Definition

**Objective**: Define how artifacts will be organized during orchestration execution, providing users with control over artifact structure.

**Actions**:
1. **Analyze the orchestration**:
   - Review the orchestration definition to understand artifact types and relationships
   - Identify the orchestration purpose and target audience
   - Understand the personas and their output artifacts

2. **Generate 3 organization options**:
   - Create 3 distinct organization schemas based on the orchestration type
   - Each option should include:
     - Folder structure diagram (using ASCII art or text description)
     - Naming conventions
     - Rationale explaining when to use this option
     - Example artifact placement
   - Options should cover different organizational philosophies (e.g., by persona, by category, by phase)

3. **Present options to user**:
   - Display all 3 options clearly with explanations
   - Ask the user to:
     - Select one of the 3 options, OR
     - Propose a custom organization structure, OR
     - Request modifications to a suggested option

4. **Create organization schema**:
   - Generate `organization-schema.md` file in the root directory (this file will be moved to the `artifacts/` folder in Step 3)
   - The schema should include:
     - Selected organization structure (or custom structure)
     - Folder mapping rules (which artifacts go where)
     - Naming conventions
     - Instructions for personas on where to place outputs
   - If user selected a default option, document it clearly
   - If user proposed custom, document their structure exactly as described

**Input Files**:
- `orchestration-definition.md` (at root, temporary)
- `requirements.md` (at root, temporary)

**Output**: `organization-schema.md` - Contains the artifact organization definition (temporarily created at root, moved to `artifacts/` folder in Step 3).

**Default Behavior**: If user does not specify preferences, use flat structure (all artifacts in `artifacts/` folder, except Orchestrator/Analyst in `artifacts/orchestration-analysis-report/`).

**Example Organization Options**:

**Option 1: By Persona** (Default)
```
artifacts/
├── requirements.md
├── orchestration-definition.md
├── organization-schema.md
├── persona-01-code-quality-reviewer/
│   └── code-quality-review.md
├── persona-02-spring-boot-specialist/
│   └── spring-boot-review.md
└── orchestration-analysis-report/
    ├── project-summary.md
    └── ...
```

**Option 2: By Category**
```
artifacts/
├── requirements.md
├── orchestration-definition.md
├── organization-schema.md
├── reviews/
│   ├── code-quality-review.md
│   └── spring-boot-review.md
├── analysis/
│   ├── gap-analysis.md
│   └── quality-metrics.md
└── summaries/
    └── project-summary.md
```

**Option 3: By Phase**
```
artifacts/
├── requirements.md
├── orchestration-definition.md
├── organization-schema.md
├── phase-1-discovery/
│   ├── code-quality-review.md
│   └── spring-boot-review.md
├── phase-2-analysis/
│   ├── gap-analysis.md
│   └── quality-metrics.md
└── phase-3-recommendations/
    └── prioritized-recommendations.md
```

---

## Step 3: Orchestration Directory Creation

**Objective**: Create a dedicated directory structure for the orchestration and move artifacts.

**Actions**:
1. Extract the orchestration name from `orchestration-definition.md`.
2. Create a new folder in the `orchestrations/` directory using the orchestration name (format: lowercase with hyphens for spaces, e.g., "My Orchestration" → `orchestrations/my-orchestration`).
3. Create an `artifacts/` subdirectory inside the newly created orchestration folder.
4. **CRITICAL - Move (not copy) files**: 
   - Move `requirements.md` from the root directory to the `artifacts/` folder in the newly created orchestration folder.
   - Move `orchestration-definition.md` from the root directory to the `artifacts/` folder in the newly created orchestration folder.
   - Move `organization-schema.md` from the root directory to the `artifacts/` folder in the newly created orchestration folder (if it exists from Step 2.6).
   - **Use move operations (mv command or equivalent) - do NOT copy files.**
5. **Create organization folders** (if specified in organization-schema.md):
   - If organization schema specifies folder structure, create the necessary subdirectories within `artifacts/`
   - Follow the structure defined in `organization-schema.md`
   - If no organization schema exists, use default flat structure
6. **MANDATORY VERIFICATION AND CLEANUP**: After moving the files, you MUST verify and clean up:
   - Check that `requirements.md` does NOT exist in the root directory
   - Check that `orchestration-definition.md` does NOT exist in the root directory
   - Check that `organization-schema.md` does NOT exist in the root directory (if it was created in Step 2.6)
   - **If any of these files still exist at root, DELETE them immediately using delete operations**
   - Verify all files exist in `orchestrations/<orchestration-name>/artifacts/`
   - **FINAL CLEANUP CHECK**: Perform a final verification that the root directory contains NO files named `requirements.md`, `orchestration-definition.md`, or `organization-schema.md`. If found, delete them immediately.
7. **CRITICAL RULE**: After Step 3 completes, `requirements.md`, `orchestration-definition.md`, and `organization-schema.md` MUST NOT exist in the root directory under ANY circumstances. These files should ONLY exist in `orchestrations/<orchestration-name>/artifacts/`. The root directory must remain clean with only the orchestrator (`orchestration-guide.md`), templates, and documentation.

**Input Files**:
- `orchestration-definition.md` (at root, temporary)
- `requirements.md` (at root, temporary)
- `organization-schema.md` (at root, temporary, if created in Step 2.6)

**Output**: A new directory named after the orchestration in `orchestrations/`, containing an `artifacts/` folder with `requirements.md`, `orchestration-definition.md`, and `organization-schema.md` (if applicable). Any organization subdirectories specified in the schema are created. The root directory must be clean (no leftover files).

**Verification Checklist** (MUST complete before proceeding to Step 4):
- [ ] `requirements.md` exists in `orchestrations/<orchestration-name>/artifacts/`
- [ ] `orchestration-definition.md` exists in `orchestrations/<orchestration-name>/artifacts/`
- [ ] `organization-schema.md` exists in `orchestrations/<orchestration-name>/artifacts/` (if created in Step 2.6)
- [ ] Organization subdirectories created (if specified in schema)
- [ ] `requirements.md` does NOT exist in root directory (if found, DELETE it)
- [ ] `orchestration-definition.md` does NOT exist in root directory (if found, DELETE it)
- [ ] `organization-schema.md` does NOT exist in root directory (if found, DELETE it)
- [ ] Root directory contains only: `orchestration-guide.md`, `templates/`, `docs/`, and `orchestrations/`
- [ ] **FINAL CHECK**: Confirmed that NO copies of `requirements.md`, `orchestration-definition.md`, or `organization-schema.md` remain at root level

---

## Step 4: Persona Specification Generation

**Objective**: Generate persona prompt files based on the orchestration definition.

**Pre-Step Verification**: Before starting this step, you MUST verify that `requirements.md`, `orchestration-definition.md`, and `organization-schema.md` do NOT exist in the root directory. **If any of these files are found at root, DELETE them immediately using delete operations.** These files should ONLY exist in `orchestrations/<orchestration-name>/artifacts/` and nowhere else. This is a mandatory cleanup step.

**Actions**:
1. Read the file `templates/persona-template.md` to understand the persona creation format.
2. Read the `artifacts/orchestration-definition.md` file in the orchestration folder (created in Step 3) to understand personas and sequence.
3. Read the `artifacts/organization-schema.md` file (if it exists) to understand artifact organization preferences.
4. Create a `personas/` subdirectory inside the orchestration folder created in Step 3 (at the same level as `artifacts/`).
5. Generate persona markdown files within the `personas/` directory according to the format specified in `templates/persona-template.md`.
6. **IMPORTANT - Include Compiler persona**: Add a final "Compiler" persona that will compile all artifacts into a unified final product. The Compiler persona should:
   - Execute after all other personas (including Analyst)
   - Read all artifacts from the orchestration
   - Generate outputs in `artifacts/final-product/` folder
   - Ensure consistent tone and language level
   - Create a polished, unified document
7. Ensure each persona file specifies output artifact locations based on:
   - Organization schema (if `organization-schema.md` exists), OR
   - Default structure: `artifacts/` folder for standard personas
   - **Orchestrator persona** and **Analyst persona** must write their artifacts to the `orchestration-analysis-report/` subfolder within the `artifacts/` folder (i.e., `artifacts/orchestration-analysis-report/`).
   - **Compiler persona** must write its artifacts to the `artifacts/final-product/` subfolder (i.e., `artifacts/final-product/`).

**Input Files**:
- `<orchestration-name>/artifacts/orchestration-definition.md` (in the artifacts folder)
- `<orchestration-name>/artifacts/organization-schema.md` (in the artifacts folder, if created in Step 2.6)
- `templates/persona-template.md`

**Output**: 
- `personas/` directory inside the orchestration folder, containing persona specification files (e.g., `01-persona-name.md`, `02-persona-name.md`, etc., plus `NN-compiler.md` as the final persona). Persona files must be numbered sequentially starting from `01`, regardless of orchestration step numbers (some orchestration steps may not have associated personas).
- The `artifacts/` directory (already created in Step 3) will receive artifacts generated by personas during orchestration execution. Artifacts will be organized according to `organization-schema.md` (if present) or default flat structure. The Orchestrator and Analyst personas will generate their artifacts in the `artifacts/orchestration-analysis-report/` subfolder. The Compiler persona will generate its artifacts in the `artifacts/final-product/` subfolder.

---

## Step 4.5: Persona Files Validation (OPTIONAL BUT RECOMMENDED)

**Objective**: Validate the persona files before proceeding to ensure they match the orchestration definition and follow the correct format.

**Actions**:
1. Read the `quality-assurance/validation-guide.md` to understand persona file validation requirements.
2. Use the Persona File Validation Checklist from `quality-assurance/validation-guide.md` to validate all persona files.
3. Check for:
   - File structure: Correct naming convention (`NN-persona-slug.md`)
   - Front-matter: Persona Name, Orchestration Name, Step #, Inputs, Outputs are complete and correct
   - CRISPE sections: All sections (Context, Role, Instructions, Style, Parameters, Examples) are present
   - File paths: All references use correct relative paths (`artifacts/` not root paths)
   - Consistency: Persona names match orchestration definition exactly (case-sensitive)
   - Completeness: Number of persona files matches number in orchestration definition
4. Fix any validation errors found before proceeding to Step 5.

**Input Files**:
- All persona files in `orchestrations/<orchestration-name>/personas/`
- `orchestrations/<orchestration-name>/artifacts/orchestration-definition.md` (for comparison)
- `quality-assurance/validation-guide.md` (for validation instructions)

**Output**: Validated persona files ready for Step 5.

**Note**: This validation step is optional but highly recommended. Skipping validation may result in errors during orchestration execution.

---

## Step 5: Orchestration Guide Generation

**Objective**: Create execution instructions for an LLM to follow the complete orchestration.

**Actions**:
1. Create a file named `orchestration-guide.md` inside the orchestration folder created in Step 3.
2. The file should contain comprehensive instructions written FOR an LLM (not for humans) that enable the LLM to:
   - Understand the orchestration process
   - Execute all personas in the correct sequence automatically
   - Read the appropriate input files for each persona
   - Generate the required outputs for each persona
   - Write all output artifacts to the `artifacts/` folder (at the same level as `personas/`), with the exception that Orchestrator and Analyst personas must write their artifacts to the `artifacts/orchestration-analysis-report/` subfolder
   - Handle the complete execution workflow without requiring the user to manually run each persona
3. The guide should be written as direct instructions to the LLM (e.g., "You are executing...", "Read the persona file...", "Create the output artifacts...")
4. Include clear instructions that the user should ask their LLM to execute this guide, not run personas manually

**Output**: `orchestration-guide.md` - Contains complete execution instructions for an LLM to run the orchestration. The instructions should specify that all artifacts generated by personas must be written to the `artifacts/` folder, except for Orchestrator and Analyst personas which must write to the `artifacts/orchestration-analysis-report/` subfolder. The guide should be written as instructions FOR the LLM, not for the user.

---

## Step 6: Documentation Generation

**Objective**: Create user-facing documentation for the orchestration system.

**Actions**:
1. Generate a `README.md` file inside the orchestration folder created in Step 3.
2. The README should include:
   - **Problem Statement**: A clear explanation of the problem this orchestration solves
   - **Project Description**: A brief overview of the orchestration system
   - **Usage Instructions**: Step-by-step guide on how to use the application/orchestration
3. **FINAL VERIFICATION - Root Directory Cleanup**: After generating the README, perform a final check of the root directory:
   - Verify that `requirements.md` does NOT exist in the root directory (if found, DELETE it)
   - Verify that `orchestration-definition.md` does NOT exist in the root directory (if found, DELETE it)
   - Verify that `organization-schema.md` does NOT exist in the root directory (if found, DELETE it)
   - Confirm the root directory contains ONLY: `orchestration-guide.md`, `templates/`, `docs/`, and `orchestrations/`
   - These files should ONLY exist in `orchestrations/<orchestration-name>/artifacts/` and nowhere else

**Output**: `README.md` - Contains project documentation and usage instructions.

---

## Final Structure

After completing all steps, the directory structure should look like:

```
multi-persona-orchestrator/
├── orchestration-guide.md            # Main orchestrator (this file)
├── templates/
│   ├── orchestration-definition-template.md
│   └── persona-template.md
├── docs/
│   └── project-structure-reference.md
└── orchestrations/
    └── <orchestration-name>/
        ├── personas/
        │   ├── 01-<persona-name>.md
        │   ├── 02-<persona-name>.md
        │   ├── ...
        │   └── NN-compiler.md        # Compiler persona (final step)
        ├── artifacts/               # All orchestration artifacts
        │   ├── requirements.md      # Moved here in Step 3
        │   ├── orchestration-definition.md    # Moved here in Step 3
        │   ├── organization-schema.md  # Moved here in Step 3 (if created in Step 2.6)
        │   ├── [organized artifacts based on organization-schema.md or default flat structure]
        │   ├── orchestration-analysis-report/  # Subfolder for Orchestrator and Analyst artifacts
        │   │   └── ...               # Reports from Orchestrator and Analyst personas
        │   └── final-product/       # Subfolder for Compiler persona artifacts
        │       ├── README.md        # Navigation and overview
        │       ├── executive-summary.md  # High-level summary
        │       ├── complete-report.md   # Main compiled document
        │       └── ...               # Additional compiled artifacts
        ├── orchestration-guide.md
        └── README.md
```

**Note**: All generated artifacts (requirements.md, orchestration-definition.md, organization-schema.md, and artifacts from personas) are contained within the `artifacts/` folder in the orchestration directory. Artifacts are organized according to `organization-schema.md` (if present) or default flat structure. The Orchestrator and Analyst personas generate their artifacts in the `artifacts/orchestration-analysis-report/` subfolder. The Compiler persona generates its artifacts in the `artifacts/final-product/` subfolder. Other personas generate their artifacts according to the organization schema or default structure. The root directory should contain only the orchestrator (`orchestration-guide.md`), templates, and documentation - no orchestration-specific files should remain at root after Step 3 completes. The `artifacts/` folder is at the same level as `personas/`.

**CRITICAL - File Cleanup Requirement**: The `requirements.md`, `orchestration-definition.md`, and `organization-schema.md` files are created at the root during Steps 1-2.6 as temporary working files, then **MUST be moved** (not copied) to the `artifacts/` folder in Step 3. 

**ABSOLUTE RULE**: After Step 3 completes, `requirements.md`, `orchestration-definition.md`, and `organization-schema.md` MUST NOT exist in the root directory. These files should ONLY exist in `orchestrations/<orchestration-name>/artifacts/`.

**If you see these files at the root directory at ANY point after Step 3 completes, they are leftover files that MUST be deleted immediately using delete operations to keep the root directory clean.**

**Before starting Step 4, always verify the root directory is clean by checking that `requirements.md`, `orchestration-definition.md`, and `organization-schema.md` do not exist at the root level. If found, delete them immediately.**

**After completing ALL steps (Step 6), perform a final verification: check the root directory and delete any remaining `requirements.md`, `orchestration-definition.md`, or `organization-schema.md` files. The root directory must contain ONLY: `orchestration-guide.md`, `templates/`, `docs/`, and `orchestrations/` - nothing else.**

