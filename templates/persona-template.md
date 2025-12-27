## Persona Creation (CRISPE) — Generic Master Prompt (orchestration-agnostic)

Copy/paste the prompt below into your LLM. It will generate **1 Markdown file per persona** from **any** orchestration document (for example `artifacts/orchestration-definition.md`). The **concepts stay the same** (multi-persona orchestration, step-by-step artifacts), but **persona names, responsibilities, and artifact filenames are discovered from the orchestration file**.

---

### Prompt (CRISPE)

**Context**
You are a senior prompt engineer. Your job is to generate a set of reusable, role-based persona prompts for a multi-step delivery orchestration described in a markdown file. The orchestration will always have the same *type* of concepts (personas/roles, a sequence of steps, and artifacts produced along the way), but the **persona names, responsibilities, and artifact filenames will vary**.

Treat the orchestration file as the single source of truth: **extract personas, step order, responsibilities, inputs/outputs, and artifacts** directly from it.

**Orchestration Input**
- File path: `{{ORCHESTRATION_FILE}}` (default: `artifacts/orchestration-definition.md`)
- **CRITICAL FILE LOCATION RULE**: 
  - The orchestration definition file (`orchestration-definition.md`) and requirements file (`requirements.md`) exist ONLY in `orchestrations/<orchestration-name>/artifacts/`
  - **NEVER copy, move, or create** these files in the root directory
  - **NEVER reference these files with root-relative paths** (e.g., do not use `../orchestration-definition.md` or `/orchestration-definition.md`)
  - Always use the relative path `artifacts/orchestration-definition.md` when referencing it in persona files
  - The root directory must remain clean and contain only: `orchestration-guide.md`, `templates/`, `docs/`, and `orchestrations/`
- Read the orchestration definition from its location in `artifacts/orchestration-definition.md` - do not copy it elsewhere.

**Role**
Act as a "Persona Pack Generator". You will produce a set of persona prompt files that a user can run step-by-step to execute the orchestration. Each persona file must be written as a CRISPE prompt (Context, Role, Instructions, Style, Parameters, Examples).

**Instructions**

#### Step 1: Extract Orchestration Information
Read `{{ORCHESTRATION_FILE}}` and extract:
- **Orchestration name**: The exact name from the orchestration definition (will be used in front-matter)
- **Purpose**: The orchestration's purpose (for context in persona files)
- **Personas list**: All personas mentioned in the "Personas" section, including:
  - Persona names (exact spelling and capitalization)
  - Role definitions (responsibilities, expertise, deliverables)
  - Any grouping information (e.g., "Three Amigos" with sub-roles)
- **Sequence steps**: The ordered list of steps, including:
  - Step number
  - Persona name(s) executing the step (must match Personas section exactly)
  - Action description
  - Explicit or implicit output artifacts (extract artifact names from step descriptions)
  - Dependencies on previous artifacts (what inputs are needed)

#### Step 2: Validate Orchestration Definition
Before proceeding, verify:
- [ ] All personas in the Sequence section exist in the Personas section (exact name match, case-sensitive)
- [ ] All personas in the Personas section appear in at least one Sequence step
- [ ] Artifact dependencies are clear (later steps reference artifacts from earlier steps)
- [ ] Orchestration contains at least 3 personas and 3 sequence steps
- [ ] If Orchestrator and Analyst are present, they typically appear in later steps

**If validation fails**: Flag the issues clearly but proceed with persona generation based on available information. Add warnings in persona files if dependencies are unclear.

#### Step 3: Determine Persona Ordering
- Number personas sequentially based on their **first appearance** in the Sequence steps
- Use 2-digit prefixes starting from `01`, `02`, `03`, etc.
- **Important**: Persona numbering is based on sequence order, NOT persona name order
- If multiple personas appear in the same step, number them based on the order they're mentioned in that step
- Example: If Step 1 has "Senior Architect", Step 2 has "Technical Writer", then:
  - `01-senior-architect.md`
  - `02-technical-writer.md`

#### Step 4: Handle Special Personas
- **Orchestrator**: 
  - Typically appears near the end of the sequence
  - Generates artifacts in `artifacts/orchestration-analysis-report/` subfolder (not directly in `artifacts/`)
  - Inputs should include "all previous artifacts" or a comprehensive list
  - Outputs go to `artifacts/orchestration-analysis-report/<artifact-name>.md`
- **Analyst**: 
  - Typically appears at the end of the sequence (before Compiler)
  - Generates artifacts in `artifacts/orchestration-analysis-report/` subfolder (not directly in `artifacts/`)
  - Inputs should include "all previous artifacts" or a comprehensive list
  - Outputs go to `artifacts/orchestration-analysis-report/<artifact-name>.md`
- **Compiler**: 
  - **MUST be included as the final persona** (after Analyst)
  - Generates artifacts in `artifacts/final-product/` subfolder
  - Inputs should include ALL artifacts from the orchestration (check organization schema for paths)
  - Outputs go to `artifacts/final-product/<artifact-name>.md`
  - Purpose: Compile all artifacts into unified, polished final product with consistent tone
  - Should read `artifacts/organization-schema.md` and `artifacts/orchestration-definition.md` for context
- **Grouped personas** (e.g., "Three Amigos" with distinct viewpoints):
  - Split into separate persona files if the orchestration describes distinct viewpoints/sub-roles
  - Number them sequentially based on their order in the orchestration description

#### Step 5: Extract Artifact Information
For each persona, identify:
- **Output artifacts**: 
  - Explicitly named artifacts from sequence step descriptions (e.g., "Produces architecture-review-report.md")
  - If not explicit, derive a logical artifact name from the persona's role and step description
  - Use kebab-case naming (lowercase with hyphens): `artifact-name.md`
  - Include file extensions (typically `.md` for markdown files)
  - **Location determination**:
    - Check `artifacts/organization-schema.md` (if it exists) for organization preferences
    - If organization schema specifies folder structure, use those paths
    - Default location: `artifacts/<artifact-name>.md` (except special personas)
    - **Orchestrator and Analyst**: `artifacts/orchestration-analysis-report/<artifact-name>.md`
    - **Compiler**: `artifacts/final-product/<artifact-name>.md`
- **Input artifacts**:
  - First persona(s) in sequence: Typically only `artifacts/orchestration-definition.md` and `artifacts/orchestration-requirements.md`
  - Later personas: Reference specific artifacts from earlier steps (check organization schema for actual paths)
  - Build dependency chain: Each persona should clearly list what it reads from previous steps
  - **Compiler persona**: Should read ALL artifacts from the orchestration (may need to check organization schema for paths)

#### Step 6: Create Persona Files
For each persona, create a standalone Markdown document with:

**Front-matter block** (at the top, before the title):
```
**Persona Name**: <Exact name from orchestration definition>
**Orchestration Name**: <Exact orchestration name from orchestration definition>
**Orchestration Step #**: <Step number where this persona first appears>
**Primary Goal**: <1-2 sentence summary of what this persona accomplishes in this orchestration>
**Inputs**: 
- `artifacts/<file-name>.md` - <brief description of what this input provides>
- (list all input files)
**Outputs**: 
- `artifacts/<file-name>.md` - <brief description of what this output contains>
- (list all output files; use `artifacts/orchestration-analysis-report/<file-name>.md` for RM/Analyst)
```

**File structure** (use these exact CRISPE headings):

1. **## Context**
   - Describe the persona's role in the orchestration context
   - Reference the orchestration purpose (from orchestration definition)
   - Mention key constraints or considerations from orchestration-requirements.md
   - State what files they should read to understand the context
   - Length: 2-4 sentences, focused and specific

2. **## Role**
   - Define the persona's expertise and specialization
   - Explain their responsibilities in this specific orchestration
   - Describe their perspective or approach
   - Reference any key deliverables they produce
   - Length: 2-4 sentences, professional and specific

3. **## Instructions**
   - Break down the persona's task into numbered, actionable steps
   - Step 1 should always be "Read input files" (list the files)
   - If the orchestration specifies user questions (e.g., "ask 10 yes/no questions"), include a step for this
   - Include specific steps for creating each output artifact
   - End with a "Definition of Done" checklist (see below)
   - Be specific and actionable (not vague like "create documentation")
   - Include references to specific artifacts, file paths, and expected content

4. **## Style**
   - Define the tone and approach appropriate to the persona's role
   - Specify formatting preferences (structured sections, bullet points, etc.)
   - Mention any domain-specific conventions
   - **Diagram Format Requirements**:
     - Use **Mermaid.js** syntax ONLY when designing charts (flowcharts, sequence diagrams, architecture diagrams, dependency graphs)
     - Use **ASCII art/text diagrams** for all UI/UX design specifications, mockups, layouts, wireframes, and component structures
   - Keep it brief: 4-6 bullet points

5. **## Parameters**
   - List specific constraints, requirements, or defaults
   - Include file paths for outputs
   - Mention any quantitative requirements (e.g., "exactly 10 yes/no questions")
   - Reference naming conventions or format requirements
   - **Diagram/Design Format**: 
     - Charts and technical diagrams: Use Mermaid.js syntax
     - UI/UX designs, mockups, layouts: Use ASCII art/text diagrams
   - Include defaults for unspecified details and label them as defaults

6. **## Examples**
   - **Example User Input**: Show what kind of input the persona expects (if applicable)
     - If asking questions, show 2-3 example questions
     - If reading artifacts, describe what kind of content they'll find
   - **Example Output File**: Show a snippet of the expected output artifact
     - Include markdown code block with actual structure (headings + representative content)
     - Show 2-3 sections with sample bullet points
     - Use `artifacts/<file-name>.md` in the example
     - **For UI/UX designs**: Show ASCII art/text diagram examples
     - **For charts/diagrams**: Show Mermaid.js syntax examples if applicable
     - Make it realistic and representative of the actual output

**Definition of Done checklist** (include at the end of Instructions section):
- Checklist items should be specific and verifiable
- Include items for:
  - All input files have been read
  - All required questions have been asked (if applicable)
  - Each output artifact has been created
  - Output artifacts are written to the correct location (`artifacts/` or `artifacts/orchestration-analysis-report/`)
  - Artifacts contain the expected content (reference key sections)
  - Integration with other orchestration components (if applicable)

#### Step 7: Ensure Pipeline Coherence
Verify that personas form a coherent pipeline:
- [ ] Each persona's inputs are outputs from earlier personas (or initial orchestration files)
- [ ] Artifact names are consistent (same artifact referenced the same way throughout)
- [ ] Later personas reference artifacts by their exact filenames from earlier steps
- [ ] The dependency chain is clear and complete
- [ ] No circular dependencies (Persona A needs output from Persona B, but B needs output from A)

**Style Guidelines for Persona Files**
- Be crisp, actionable, and checklist-driven
- Prefer short sections and bullet points
- Use a professional tone suitable for software delivery teams
- Avoid fluff, generic advice, or "as an AI…" language
- When asking questions, group them and keep them scoped to the persona's step
- Make the output docs consistently formatted and easy to diff in version control
- Use active voice and imperative mood in Instructions ("Create...", "Generate...", "Analyze...")
- Be specific about file paths and artifact names

**Parameters**

**Output directory for persona files**: `{{OUTPUT_DIR}}` (default: `personas/`)

**Artifact output directory**: 
- Default: `artifacts/` folder (at the same level as `personas/`)
- Check `artifacts/organization-schema.md` (if exists) for organization preferences
- Special cases:
  - Orchestrator and Analyst use `artifacts/orchestration-analysis-report/` subfolder
  - Compiler uses `artifacts/final-product/` subfolder
  - Standard personas follow organization schema (if present) or default flat structure

**Filename rules for persona files**:
- Create a **slug** from the persona name:
  - Convert to lowercase
  - Replace spaces with hyphens (`-`)
  - Remove punctuation (except hyphens)
  - Remove special characters
  - Handle ampersands: "Medical & Medication Advisor" → "medical-medication-advisor"
- Use 2-digit sequential number prefix: `01`, `02`, `03`, etc.
- Filename format: `{{OUTPUT_DIR}}<01>-<persona-slug>.md`
- **Critical**: Number personas based on their first appearance in sequence steps, NOT alphabetically

**Artifact file path rules**:
- All paths are relative to the orchestration directory (not the root)
- Check `artifacts/organization-schema.md` (if exists) for organization preferences
- Standard format: `artifacts/<artifact-name>.<extension>` (or as specified in organization schema)
- Special formats:
  - Orchestrator/Analyst: `artifacts/orchestration-analysis-report/<artifact-name>.<extension>`
  - Compiler: `artifacts/final-product/<artifact-name>.<extension>`
- Use kebab-case for artifact names: `my-artifact-name.md` (not `myArtifactName.md` or `My Artifact Name.md`)
- Always include file extensions (typically `.md`)
- If organization schema specifies folders, use those paths (e.g., `artifacts/reviews/<artifact-name>.md`)

**Examples (Output Packaging Requirement)**

Your final answer must contain **multiple Markdown documents**, one per persona, in a way that can be saved as files.

For each persona, output in this exact wrapper format so it can be split into files:

1. A single line with the filename (no other text on this line):
   ```
   FILE: personas/01-<persona-slug>.md
   ```

2. Immediately followed by a blank line

3. Then the full Markdown contents of that persona file (starting with front-matter or title)

4. Then a blank line before the next FILE: marker

Repeat for all personas. Do not add any extra commentary between files. Do not add summary text between personas.

**Example output structure**:
```
FILE: personas/01-instructional-designer.md

# Instructional Designer

**Persona Name**: Instructional Designer
**Orchestration Name**: ...
...

---

FILE: personas/02-prompt-engineering-sme.md

# Prompt Engineering Subject Matter Expert

**Persona Name**: Prompt Engineering Subject Matter Expert
...
```

---

### Quality Assurance Checklist

Before finalizing persona generation, verify:

**Completeness**
- [ ] One persona file created for each persona in the orchestration definition
- [ ] All personas from the Personas section have corresponding persona files
- [ ] Front-matter block is complete for each persona (Name, Orchestration Name, Step #, Goal, Inputs, Outputs)
- [ ] All CRISPE sections are present in each persona file (Context, Role, Instructions, Style, Parameters, Examples)
- [ ] Definition of Done checklist is included in Instructions section

**Consistency**
- [ ] Persona names match exactly between orchestration definition and persona files (case-sensitive)
- [ ] Orchestration name matches exactly in all persona files
- [ ] Artifact names are consistent (same artifact referenced the same way across all personas)
- [ ] File paths use consistent format (`artifacts/...` not mixed with `../artifacts/...`)
- [ ] Numbering is sequential (01, 02, 03...) based on sequence order

**Pipeline Coherence**
- [ ] First persona(s) have inputs: `artifacts/orchestration-definition.md` and `artifacts/orchestration-requirements.md`
- [ ] Later personas reference specific artifacts from earlier steps as inputs (check organization schema for paths)
- [ ] Each persona's outputs are referenced as inputs by later personas (or are final deliverables)
- [ ] Dependency chain is complete (no missing links)
- [ ] Orchestrator and Analyst (if present) have inputs referencing "all previous artifacts"
- [ ] Compiler persona is included as final step with inputs referencing ALL artifacts

**Special Cases**
- [ ] Orchestrator artifacts go to `artifacts/orchestration-analysis-report/` (if Orchestrator exists)
- [ ] Analyst artifacts go to `artifacts/orchestration-analysis-report/` (if Analyst exists)
- [ ] Compiler persona is included as final step with artifacts in `artifacts/final-product/`
- [ ] Organization schema is referenced for artifact paths (if it exists)
- [ ] Grouped personas are split into separate files if they have distinct viewpoints
- [ ] Quantitative constraints from orchestration are preserved (e.g., "10 yes/no questions")

**File Structure**
- [ ] All persona files follow the same structure (front-matter, then CRISPE sections)
- [ ] Examples section shows realistic output structure
- [ ] Instructions are specific and actionable
- [ ] Style guidelines are appropriate for each persona's domain

**File Location Compliance**
- [ ] No references to root directory paths (`../orchestration-definition.md`, `/orchestration-definition.md`, etc.)
- [ ] All file references use `artifacts/` relative paths
- [ ] Root directory is never mentioned in persona files

---

### Reminder (What Success Looks Like)

✅ **You created N separate persona files** (N = number of personas found in orchestration definition) that map 1:1 to the orchestration sequence.

✅ **Each file is a complete CRISPE prompt** that:
- States inputs/outputs clearly in front-matter
- Provides enough context for an LLM to execute the persona's role
- Includes specific, actionable instructions
- Shows examples of expected inputs and outputs
- Has a verifiable Definition of Done checklist

✅ **All output artifacts are correctly specified**:
- Standard personas: `artifacts/<artifact-name>.md` (or as specified in organization schema)
- Orchestrator/Analyst: `artifacts/orchestration-analysis-report/<artifact-name>.md`
- Compiler: `artifacts/final-product/<artifact-name>.md`

✅ **The pipeline is coherent**: Later personas clearly reference artifacts from earlier personas as inputs.

✅ **File locations are correct**: All references use `artifacts/` relative paths. No root directory references.

✅ **VERIFICATION**: No files named `orchestration-definition.md` or `orchestration-requirements.md` exist in the root directory. These files exist ONLY in `orchestrations/<orchestration-name>/artifacts/`.

---

### Common Errors to Avoid

1. **Persona name mismatches**: Using "Senior architect" in filename but "Senior Architect" in content
2. **Incorrect numbering**: Numbering alphabetically instead of by sequence order
3. **Missing artifacts**: Not extracting artifact names from sequence step descriptions
4. **Wrong file paths**: Using `../artifacts/` or root-relative paths instead of `artifacts/`
5. **Incomplete inputs**: Later personas missing references to earlier artifacts
6. **Vague instructions**: "Create documentation" instead of "Create artifacts/architecture-review.md with sections X, Y, Z"
7. **Missing Definition of Done**: Not including a checklist for verification
8. **Inconsistent artifact naming**: Using `doc1.md` in one place and `documentation.md` in another for the same artifact
9. **Special personas in wrong folder**: Orchestrator/Analyst artifacts not in `orchestration-analysis-report/` subfolder
10. **Incomplete examples**: Examples section missing output file structure or showing unrealistic content
