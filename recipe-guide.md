# Prompt Recipe Generator - Recipe Guide

This document outlines the step-by-step process for generating a complete AI recipe system. Follow these steps sequentially to create all necessary components.

## Overview

The recipe generator creates a structured workspace containing recipe definitions, persona specifications, execution instructions, and documentation. Each step builds upon the previous one to produce a complete, executable recipe system.

**Process Flow**:
1. Collect requirements and propose personas
2. Generate recipe definition
3. **Validate recipe definition** (optional but recommended)
4. Create directory structure and move files
5. Generate persona files
6. **Validate persona files** (optional but recommended)
7. Create execution guide
8. Generate documentation

Validation steps (2.5 and 4.5) are optional but highly recommended to catch errors early and ensure recipe quality.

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
1. **Step 1.1 - Recipe Type Collection**:
   - Prompt the user to describe the type of AI recipe they want to accomplish.
   - **STOP HERE** and wait for the user's response before proceeding to Step 1.2.
   - Save the user's recipe description to a file named `recipe-requirements.md` in the root directory (this file will be moved to the `artifacts/` folder in Step 3).
   - Analyse the `recipe-requirements.md` document and propose improvement to make the requirement easier for an llm to understand the scope of the project..

2. **Step 1.2 - Persona Proposal** (proceed only after receiving the recipe type from Step 1.1):
   - Based on the recipe type provided in Step 1.1, propose a numbered list of 10 personas to use to accomplish their goal. Let them know that they can add personas if the ones in the list do not fully address their needs. In the list of 10 personas, you must include TWO default personas:
     - **Recipe Manager persona** (coordination focus) that will:
       - Ensure all personas complete their work successfully
       - Track completion status and deadlines
       - Create a short summary report that compiles the main information from each artifact generated
       - Generate a project status dashboard showing overall recipe progress
       - Coordinate communication between personas
       - **Generate all artifacts in the `recipe-analysis-report/` folder** (created as a subdirectory within the `artifacts/` folder)
     - **Recipe Analyst persona** (analysis focus) that will:
       - Analyze all artifacts and create a comprehensive report that identifies contradictions between artifacts
       - Identify trends and insights across all generated artifacts
       - Perform gap analysis to identify missing elements or unaddressed requirements
       - Create quality metrics and completeness scoring for all artifacts
       - Generate risk assessment reports with mitigation strategies
       - Produce prioritized recommendations with implementation roadmaps
       - **Generate all artifacts in the `recipe-analysis-report/` folder** (created as a subdirectory within the `artifacts/` folder)
   - Ask the user if they want the personas to ask them 10 yes-or-no questions to help understand the scope of their project.
   - Append the persona list and any additional user responses to the `recipe-requirements.md` file in the root directory (this file will be moved to the `artifacts/` folder in Step 3).

**Output**: `recipe-requirements.md` - Contains the user's initial requirements and vision (temporarily created at root, moved to `artifacts/` folder in Step 3).

---

## Step 2: Recipe Definition Generation

**Objective**: Create a structured recipe definition based on the brain dump.

**Actions**:
1. Read the file `templates/recipe-definition-template.md` to understand the required questions.
2. Use the content from `recipe-requirements.md` to answer the questions in `templates/recipe-definition-template.md`.
3. Generate a new file named `recipe-definition.md` containing the structured recipe definition in the root directory (this file will be moved to the `artifacts/` folder in Step 3).

**Input Files**:
- `recipe-requirements.md`
- `templates/recipe-definition-template.md`

**Output**: `recipe-definition.md` - Contains the structured recipe definition with name, purpose, personas, and sequence (temporarily created at root, moved to `artifacts/` folder in Step 3).

---

## Step 2.5: Recipe Definition Validation

**Objective**: Validate the recipe definition before proceeding to ensure quality and completeness.

**Actions**:
1. Read the `quality-assurance/validation-guide.md` to understand validation requirements.
2. Use the Quality Assurance Checklist from `templates/recipe-definition-template.md` to validate the recipe definition.
3. Check for:
   - Completeness: Recipe name, purpose, personas, and sequence are all present
   - Consistency: Persona names match between Personas and Sequence sections (case-sensitive)
   - Logic: Sequence steps are in logical dependency order
   - Clarity: Each step is specific and actionable
4. Fix any validation errors found before proceeding to Step 3.

**Input Files**:
- `recipe-definition.md` (at root, temporary)
- `templates/recipe-definition-template.md` (for Quality Assurance Checklist)
- `quality-assurance/validation-guide.md` (for validation instructions)

**Output**: Validated `recipe-definition.md` ready for Step 3.

**Note**: This validation step is optional but highly recommended. Skipping validation may result in errors that are harder to fix later in the process.

---

## Step 3: Recipe Directory Creation

**Objective**: Create a dedicated directory structure for the recipe and move artifacts.

**Actions**:
1. Extract the recipe name from `recipe-definition.md`.
2. Create a new folder in the `recipes/` directory using the recipe name (format: lowercase with hyphens for spaces, e.g., "My Recipe" → `recipes/my-recipe`).
3. Create an `artifacts/` subdirectory inside the newly created recipe folder.
4. **CRITICAL - Move (not copy) files**: 
   - Move `recipe-requirements.md` from the root directory to the `artifacts/` folder in the newly created recipe folder.
   - Move `recipe-definition.md` from the root directory to the `artifacts/` folder in the newly created recipe folder.
   - **Use move operations (mv command or equivalent) - do NOT copy files.**
5. **MANDATORY VERIFICATION AND CLEANUP**: After moving the files, you MUST verify and clean up:
   - Check that `recipe-requirements.md` does NOT exist in the root directory
   - Check that `recipe-definition.md` does NOT exist in the root directory
   - **If either file still exists at root, DELETE it immediately using delete operations**
   - Verify both files exist in `recipes/<recipe-name>/artifacts/`
   - **FINAL CLEANUP CHECK**: Perform a final verification that the root directory contains NO files named `recipe-requirements.md` or `recipe-definition.md`. If found, delete them immediately.
6. **CRITICAL RULE**: After Step 3 completes, `recipe-requirements.md` and `recipe-definition.md` MUST NOT exist in the root directory under ANY circumstances. These files should ONLY exist in `recipes/<recipe-name>/artifacts/`. The root directory must remain clean with only the orchestrator (`recipe-guide.md`), templates, and documentation.

**Input Files**:
- `recipe-definition.md` (at root, temporary)
- `recipe-requirements.md` (at root, temporary)

**Output**: A new directory named after the recipe in `recipes/`, containing an `artifacts/` folder with `recipe-requirements.md` and `recipe-definition.md`. The root directory must be clean (no leftover files).

**Verification Checklist** (MUST complete before proceeding to Step 4):
- [ ] `recipe-requirements.md` exists in `recipes/<recipe-name>/artifacts/`
- [ ] `recipe-definition.md` exists in `recipes/<recipe-name>/artifacts/`
- [ ] `recipe-requirements.md` does NOT exist in root directory (if found, DELETE it)
- [ ] `recipe-definition.md` does NOT exist in root directory (if found, DELETE it)
- [ ] Root directory contains only: `recipe-guide.md`, `templates/`, `docs/`, and `recipes/`
- [ ] **FINAL CHECK**: Confirmed that NO copies of `recipe-requirements.md` or `recipe-definition.md` remain at root level

---

## Step 4: Persona Specification Generation

**Objective**: Generate persona prompt files based on the recipe definition.

**Pre-Step Verification**: Before starting this step, you MUST verify that `recipe-requirements.md` and `recipe-definition.md` do NOT exist in the root directory. **If either file is found at root, DELETE it immediately using delete operations.** These files should ONLY exist in `recipes/<recipe-name>/artifacts/` and nowhere else. This is a mandatory cleanup step.

**Actions**:
1. Read the file `templates/persona-template.md` to understand the persona creation format.
2. Use the content from the `artifacts/recipe-definition.md` file in the recipe folder (created in Step 3) to answer the questions and generate persona specifications.
3. Create a `personas/` subdirectory inside the recipe folder created in Step 3 (at the same level as `artifacts/`).
4. Generate persona markdown files within the `personas/` directory according to the format specified in `templates/persona-template.md`.
5. Ensure each persona file specifies that its output artifacts should be written to the `artifacts/` folder, with the following exception:
   - **Recipe Manager persona** and **Recipe Analyst persona** must write their artifacts to the `recipe-analysis-report/` subfolder within the `artifacts/` folder (i.e., `artifacts/recipe-analysis-report/`).

**Input Files**:
- `<recipe-name>/artifacts/recipe-definition.md` (in the artifacts folder)
- `templates/persona-template.md`

**Output**: 
- `personas/` directory inside the recipe folder, containing one or more persona specification files (e.g., `01-persona-name.md`, `02-persona-name.md`, etc.). Persona files must be numbered sequentially starting from `01`, regardless of recipe step numbers (some recipe steps may not have associated personas).
- The `artifacts/` directory (already created in Step 3) will receive artifacts generated by personas during recipe execution. The Recipe Manager and Recipe Analyst personas will generate their artifacts in the `artifacts/recipe-analysis-report/` subfolder.

---

## Step 4.5: Persona Files Validation (OPTIONAL BUT RECOMMENDED)

**Objective**: Validate the persona files before proceeding to ensure they match the recipe definition and follow the correct format.

**Actions**:
1. Read the `quality-assurance/validation-guide.md` to understand persona file validation requirements.
2. Use the Persona File Validation Checklist from `quality-assurance/validation-guide.md` to validate all persona files.
3. Check for:
   - File structure: Correct naming convention (`NN-persona-slug.md`)
   - Front-matter: Persona Name, Recipe Name, Step #, Inputs, Outputs are complete and correct
   - CRISPE sections: All sections (Context, Role, Instructions, Style, Parameters, Examples) are present
   - File paths: All references use correct relative paths (`artifacts/` not root paths)
   - Consistency: Persona names match recipe definition exactly (case-sensitive)
   - Completeness: Number of persona files matches number in recipe definition
4. Fix any validation errors found before proceeding to Step 5.

**Input Files**:
- All persona files in `recipes/<recipe-name>/personas/`
- `recipes/<recipe-name>/artifacts/recipe-definition.md` (for comparison)
- `quality-assurance/validation-guide.md` (for validation instructions)

**Output**: Validated persona files ready for Step 5.

**Note**: This validation step is optional but highly recommended. Skipping validation may result in errors during recipe execution.

---

## Step 5: Recipe Execution Guide Generation

**Objective**: Create execution instructions for an LLM to follow the complete recipe.

**Actions**:
1. Create a file named `recipe-execution-guide.md` inside the recipe folder created in Step 3.
2. The file should contain comprehensive instructions written FOR an LLM (not for humans) that enable the LLM to:
   - Understand the recipe process
   - Execute all personas in the correct sequence automatically
   - Read the appropriate input files for each persona
   - Generate the required outputs for each persona
   - Write all output artifacts to the `artifacts/` folder (at the same level as `personas/`), with the exception that Recipe Manager and Recipe Analyst personas must write their artifacts to the `artifacts/recipe-analysis-report/` subfolder
   - Handle the complete execution workflow without requiring the user to manually run each persona
3. The guide should be written as direct instructions to the LLM (e.g., "You are executing...", "Read the persona file...", "Create the output artifacts...")
4. Include clear instructions that the user should ask their LLM to execute this guide, not run personas manually

**Output**: `recipe-execution-guide.md` - Contains complete execution instructions for an LLM to run the recipe. The instructions should specify that all artifacts generated by personas must be written to the `artifacts/` folder, except for Recipe Manager and Recipe Analyst personas which must write to the `artifacts/recipe-analysis-report/` subfolder. The guide should be written as instructions FOR the LLM, not for the user.

---

## Step 6: Documentation Generation

**Objective**: Create user-facing documentation for the recipe system.

**Actions**:
1. Generate a `README.md` file inside the recipe folder created in Step 3.
2. The README should include:
   - **Problem Statement**: A clear explanation of the problem this recipe solves
   - **Project Description**: A brief overview of the recipe system
   - **Usage Instructions**: Step-by-step guide on how to use the application/recipe
3. **FINAL VERIFICATION - Root Directory Cleanup**: After generating the README, perform a final check of the root directory:
   - Verify that `recipe-requirements.md` does NOT exist in the root directory (if found, DELETE it)
   - Verify that `recipe-definition.md` does NOT exist in the root directory (if found, DELETE it)
   - Confirm the root directory contains ONLY: `recipe-guide.md`, `templates/`, `docs/`, and `recipes/`
   - These files should ONLY exist in `recipes/<recipe-name>/artifacts/` and nowhere else

**Output**: `README.md` - Contains project documentation and usage instructions.

---

## Final Structure

After completing all steps, the directory structure should look like:

```
prompt-recipe-generator/
├── recipe-guide.md                   # Main orchestrator (this file)
├── templates/
│   ├── recipe-definition-template.md
│   └── persona-template.md
├── docs/
│   └── project-structure-reference.md
└── recipes/
    └── <recipe-name>/
        ├── personas/
        │   ├── 01-<persona-name>.md
        │   ├── 02-<persona-name>.md
        │   └── ...
        ├── artifacts/               # All recipe artifacts
        │   ├── recipe-requirements.md  # Moved here in Step 3
        │   ├── recipe-definition.md    # Moved here in Step 3
        │   ├── recipe-analysis-report/  # Subfolder for Recipe Manager and Recipe Analyst artifacts
        │   │   └── ...               # Reports from Recipe Manager and Recipe Analyst personas
        │   └── ...                   # Additional artifact files produced by other personas during recipe execution
        ├── recipe-execution-guide.md
        └── README.md
```

**Note**: All generated artifacts (recipe-requirements.md, recipe-definition.md, and artifacts from personas) are contained within the `artifacts/` folder in the recipe directory. The Recipe Manager and Recipe Analyst personas generate their artifacts in the `artifacts/recipe-analysis-report/` subfolder, while other personas generate their artifacts directly in the `artifacts/` folder. The root directory should contain only the orchestrator (`recipe-guide.md`), templates, and documentation - no recipe-specific files should remain at root after Step 3 completes. The `artifacts/` folder is at the same level as `personas/`.

**CRITICAL - File Cleanup Requirement**: The `recipe-requirements.md` and `recipe-definition.md` files are created at the root during Steps 1-2 as temporary working files, then **MUST be moved** (not copied) to the `artifacts/` folder in Step 3. 

**ABSOLUTE RULE**: After Step 3 completes, `recipe-requirements.md` and `recipe-definition.md` MUST NOT exist in the root directory. These files should ONLY exist in `recipes/<recipe-name>/artifacts/`.

**If you see these files at the root directory at ANY point after Step 3 completes, they are leftover files that MUST be deleted immediately using delete operations to keep the root directory clean.**

**Before starting Step 4, always verify the root directory is clean by checking that neither `recipe-requirements.md` nor `recipe-definition.md` exist at the root level. If found, delete them immediately.**

**After completing ALL steps (Step 6), perform a final verification: check the root directory and delete any remaining `recipe-requirements.md` or `recipe-definition.md` files. The root directory must contain ONLY: `recipe-guide.md`, `templates/`, `docs/`, and `recipes/` - nothing else.**

