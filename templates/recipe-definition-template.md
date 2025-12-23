# Recipe Definition Questions (Enhanced Version)

This document defines the required questions and structure for creating a recipe definition. When generating a recipe, answer these questions in the specified order and format.

**CRITICAL: Before finalizing the recipe definition, verify all validation rules in the "Quality Assurance Checklist" section below.**

---

## Question Sequence

Questions must be answered in the following order:

### 1. Recipe Name

**Field**: `name`  
**Type**: String  
**Description**: The name of the recipe  
**Format**: 
- Plain text, descriptive name
- Should be concise but informative (3-10 words)
- Use title case (e.g., "Microservice Architecture Review")
- Avoid special characters except hyphens and spaces

**Validation Rules**:
- ✅ Must not be empty
- ✅ Must be unique within the recipes directory
- ✅ Must be suitable for use as a directory name (will be slugified: lowercase, spaces→hyphens)

**Example**: "Microservice Architecture Review"

**Anti-examples** (what to avoid):
- ❌ "Recipe" (too generic)
- ❌ "My recipe for doing stuff" (too vague)
- ❌ "Recipe_#1" (special characters, not descriptive)

---

### 2. Purpose

**Field**: `purpose`  
**Type**: String (paragraph)  
**Description**: A clear, comprehensive explanation of what the recipe accomplishes and why it exists  

**Format Requirements**:
- Minimum 2-3 sentences, maximum 2-3 paragraphs
- Should answer: What problem does this solve? Who benefits? What outcome is expected?
- Must align with the recipe name
- Should reference key personas or domains involved

**Validation Rules**:
- ✅ Must clearly state the recipe's objective
- ✅ Must explain the "why" (not just the "what")
- ✅ Must be specific enough that a reader understands the scope
- ✅ Must not contradict information in recipe-requirements.md

**Example**: "This recipe helps teams analyze and document microservice boundaries, dependencies, and integration points to ensure proper service separation and identify potential architectural issues. It produces comprehensive documentation that enables informed decisions about service decomposition and integration strategies."

**Anti-examples**:
- ❌ "This recipe does stuff." (too vague)
- ❌ "A recipe." (not descriptive)
- ❌ Very long paragraph without clear structure (hard to parse)

---

### 3. Personas

**Field**: `personas`  
**Type**: Array of objects  
**Description**: List of personas/roles used in the recipe, each with a role definition  

**Format Requirements**:
Each persona entry must include:
- **Persona name**: Clear, professional role name (e.g., "Senior Architect", "Medical & Medication Advisor")
- **Role definition**: 2-4 sentences describing:
  1. Their primary responsibilities in this recipe
  2. Their perspective or expertise area
  3. Key deliverables or artifacts they produce (if applicable)
  4. Their position in the recipe (early/late stage, coordination, etc.)

**Critical Requirements**:
- ✅ **Must include** "Recipe Manager" persona (if not explicitly excluded by user)
- ✅ **Must include** "Recipe Analyst" persona (if not explicitly excluded by user)
- ✅ Each persona name must be unique within the recipe
- ✅ Persona names must match exactly how they appear in sequence steps (case-sensitive)
- ✅ Minimum 3 personas, typically 5-12 personas
- ✅ Each persona should have distinct responsibilities (avoid overlap)
- ✅ Personas mentioned in sequence steps must be defined here

**Format Template**:
```
<Persona Name>: <Primary responsibility>. <Expertise/perspective>. <Key deliverables or position in recipe>.
```

**Example**:
```
Recipe Manager: Assures all personas complete their work successfully. Tracks completion status and deadlines. Creates summary reports and status dashboards. Coordinates communication between personas. Generates artifacts in the recipe-analysis-report folder.

Senior Architect: Analyzes service boundaries, dependencies, and how this fits the broader system. Focuses on architectural patterns, integration points, and long-term maintainability. Produces architecture review reports and dependency maps.
```

**Validation Checklist for Personas**:
- [ ] All personas from recipe-requirements.md are represented
- [ ] Recipe Manager and Recipe Analyst are included (unless explicitly excluded)
- [ ] Each persona has 2-4 sentences of role definition
- [ ] Persona names are consistent (case, spelling) throughout document
- [ ] No duplicate persona names
- [ ] Personas mentioned in sequence steps exist in this section
- [ ] Role definitions are specific and actionable (not generic)

**Anti-examples**:
- ❌ "Person A: Does things." (too vague, no context)
- ❌ "Manager" (name too generic, needs more specificity)
- ❌ Listing personas that are never referenced in sequence steps

---

### 4. Sequence

**Field**: `sequence`  
**Type**: Ordered list  
**Description**: Numbered steps that define the execution order of the recipe  

**Format Requirements**:
Each sequence step must:
- Be numbered sequentially starting from 1
- Be written in the format: `<Persona Name> <action description>` or `<action description> (by <Persona Name>)`
- Clearly identify which persona(s) execute the step
- Describe a specific, actionable activity
- Reference any input artifacts from previous steps
- Specify what output artifact(s) are produced (implicitly or explicitly)

**Structure Template**:
```
1. <Persona Name> <action> - <brief description of what they do, referencing inputs if applicable>. <Expected output artifact(s)>.
```

**Critical Requirements**:
- ✅ Steps must be numbered sequentially (1, 2, 3, ...)
- ✅ Every step must reference at least one persona (by name, exactly as written in Personas section)
- ✅ Steps should build upon previous steps (later steps can reference earlier artifacts)
- ✅ Steps must be in logical dependency order (prerequisites come first)
- ✅ Each step should produce at least one identifiable artifact (even if implicit)
- ✅ Persona names in sequence must match Personas section exactly (case-sensitive)
- ✅ Recipe Manager typically appears in later steps (coordination role)
- ✅ Recipe Analyst typically appears in final steps (analysis role)

**Example**:
```
1. Senior Architect reviews existing service documentation and analyzes current architecture - Reviews existing service documentation and codebase structure. Produces architecture analysis document.

2. Senior Architect maps service boundaries and dependencies - Creates dependency maps based on analysis, identifying service boundaries and integration points. Produces service boundary diagram and dependency graph.

3. Technical Writer generates architecture review report - Compiles findings from previous steps into comprehensive documentation. Produces architecture-review-report.md.

4. Recipe Manager compiles summary report and status dashboard - Reviews all artifacts, creates executive summary, and tracks completion status. Produces project-summary.md and status-dashboard.md in recipe-analysis-report folder.

5. Recipe Analyst performs gap analysis and quality assessment - Analyzes all artifacts for contradictions, missing elements, and quality issues. Produces gap-analysis.md and quality-metrics.md in recipe-analysis-report folder.
```

**Validation Checklist for Sequence**:
- [ ] Steps are numbered sequentially starting from 1
- [ ] Every step explicitly references at least one persona
- [ ] All referenced personas exist in the Personas section (exact name match, case-sensitive)
- [ ] Steps are in logical dependency order
- [ ] Later steps that need earlier artifacts can clearly identify them
- [ ] Recipe Manager step appears (typically near end)
- [ ] Recipe Analyst step appears (typically at end)
- [ ] Each step is specific and actionable (not vague)
- [ ] Steps are mutually exclusive or clearly sequential (no circular dependencies)
- [ ] Total number of steps is reasonable (typically 4-15 steps)

**Anti-examples**:
- ❌ "1. Do something" (no persona, too vague)
- ❌ "1. Architect reviews docs. 2. Architect reviews docs." (duplicate/redundant)
- ❌ "1. Manager coordinates. 2. Analyst analyzes." (Manager needs artifacts that don't exist yet)
- ❌ Referencing persona names with different casing (e.g., "Senior architect" vs "Senior Architect")

---

### 5. Artifact Dependencies (New Section)

**Field**: `artifact_dependencies`  
**Type**: Mapping/Reference  
**Description**: Explicit mapping of which artifacts each step produces and consumes  

**Format**: This is an internal validation structure - the sequence steps should implicitly show dependencies, but this section helps verify completeness.

**Critical Requirements**:
- ✅ First steps in sequence should not require input artifacts (or only require recipe-requirements.md)
- ✅ Each step should produce at least one identifiable artifact
- ✅ Steps should reference input artifacts by name when needed
- ✅ Artifact names should be consistent and follow naming conventions:
  - Use kebab-case (lowercase with hyphens)
  - Use descriptive names (e.g., `architecture-analysis.md`, not `doc1.md`)
  - Include file extensions (.md, .json, etc.)
  - Recipe Manager and Recipe Analyst artifacts go in `recipe-analysis-report/` subfolder

**Example Validation**:
- Step 1: Inputs: `recipe-requirements.md` → Outputs: `architecture-analysis.md`
- Step 2: Inputs: `architecture-analysis.md` → Outputs: `service-boundaries.md`, `dependency-graph.md`
- Step 3: Inputs: `architecture-analysis.md`, `service-boundaries.md` → Outputs: `review-report.md`
- Step 4 (RM): Inputs: all previous artifacts → Outputs: `recipe-analysis-report/project-summary.md`
- Step 5 (Analyst): Inputs: all previous artifacts → Outputs: `recipe-analysis-report/gap-analysis.md`

---

### 6. Move Recipe Requirements to Artifacts Folder

**Field**: `recipe_requirements_location`  
**Type**: File operation  
**Description**: Move the `recipe-requirements.md` file to the artifacts folder in the newly created recipe folder  

**Format**: Move `recipe-requirements.md` from the root directory to the artifacts folder (e.g., `<recipe-name>/artifacts/recipe-requirements.md`)  

**Example**: For a recipe named "feature-request-acceptance", move `recipe-requirements.md` to `feature-request-acceptance/artifacts/recipe-requirements.md`

**Critical Requirements**:
- ✅ Must be moved (not copied) - original file deleted from root
- ✅ Must verify file doesn't exist at root after move
- ✅ File path must be exactly `recipes/<recipe-name>/artifacts/recipe-requirements.md`

---

## Diagram and Design Format Requirements

**Chart/Diagram Format**:
- Use **Mermaid.js** syntax ONLY when designing charts (e.g., flowcharts, sequence diagrams, architecture diagrams, dependency graphs)
- Mermaid.js charts should be used for technical/system diagrams that benefit from visual rendering
- Do not use Mermaid.js for UI/UX design mockups or layouts

**UI/UX Design Format**:
- Use **ASCII art/text diagrams** for all UI/UX design specifications, mockups, and layouts
- ASCII should be used for wireframes, page layouts, component structures, and user interface descriptions
- This ensures UI/UX designs are readable in plain text format without requiring rendering

## Expected Output Format

When generating a recipe definition file (e.g., `recipe-definition.md`), structure it as follows:

```markdown
# <Recipe Name>

## Purpose
<purpose description - 2-3 sentences minimum>

## Personas

<Persona Name 1>: <Role definition with 2-4 sentences covering responsibilities, expertise, and deliverables>.
<Persona Name 2>: <Role definition>.
...

## Sequence

1. <Persona Name> <action description> - <what they do>. <Expected output artifact(s)>.
2. <Persona Name> <action description> - <what they do, referencing inputs if applicable>. <Expected output artifact(s)>.
...
```

**Formatting Requirements**:
- Use markdown headers (# for title, ## for sections)
- Use numbered lists (1., 2., 3.) for sequence
- Use consistent capitalization for persona names
- Use periods to end persona definitions
- Keep lines under 120 characters where possible for readability

---

## Quality Assurance Checklist

**CRITICAL: Before finalizing the recipe definition, verify ALL items below:**

### Completeness Checks
- [ ] Recipe name is present and descriptive
- [ ] Purpose section has at least 2-3 sentences
- [ ] Personas section has at least 3 personas (typically 5-12)
- [ ] Sequence section has at least 4 steps (typically 4-15)
- [ ] Recipe Manager persona is included (unless explicitly excluded)
- [ ] Recipe Analyst persona is included (unless explicitly excluded)

### Consistency Checks
- [ ] All persona names in Sequence section match Personas section exactly (case-sensitive)
- [ ] Persona names use consistent capitalization throughout
- [ ] All personas listed in Personas section are referenced in at least one sequence step
- [ ] Recipe name matches the intended directory name (when slugified)
- [ ] Purpose aligns with recipe-requirements.md content

### Logic and Dependency Checks
- [ ] Sequence steps are in logical dependency order
- [ ] First steps don't require artifacts that don't exist
- [ ] Later steps can clearly identify their input artifacts
- [ ] Recipe Manager step comes after other personas have produced artifacts
- [ ] Recipe Analyst step comes after all other personas have completed
- [ ] No circular dependencies between steps
- [ ] Steps are mutually exclusive or clearly sequential

### Clarity and Actionability Checks
- [ ] Each sequence step clearly identifies the executing persona
- [ ] Each sequence step describes a specific, actionable activity
- [ ] Persona role definitions are specific (not generic)
- [ ] Purpose is clear and specific enough to understand scope
- [ ] Steps are written in active voice where possible

### File Structure Checks
- [ ] Recipe name is suitable for directory naming (no special characters)
- [ ] References to artifacts use consistent naming (kebab-case, descriptive)
- [ ] Recipe Manager and Recipe Analyst artifacts reference `recipe-analysis-report/` folder

### Cross-Reference with Requirements
- [ ] All personas from recipe-requirements.md are represented
- [ ] Recipe purpose aligns with requirements description
- [ ] Any specific requirements (e.g., "10 yes/no questions") are preserved

---

## Common Errors to Avoid

1. **Persona Name Mismatches**: Referencing "Senior architect" in sequence but "Senior Architect" in personas section
2. **Missing Dependencies**: Step 5 needs artifact from Step 3, but Step 3 doesn't produce that artifact
3. **Vague Steps**: "Do analysis" instead of "Senior Architect analyzes service boundaries and creates architecture-analysis.md"
4. **Duplicate Personas**: Listing the same persona twice with different names
5. **Missing Default Personas**: Forgetting to include Recipe Manager or Recipe Analyst
6. **Circular Dependencies**: Step 1 needs output from Step 5, but Step 5 needs output from Step 1
7. **Unused Personas**: Defining personas that are never referenced in sequence steps
8. **Incomplete Role Definitions**: "Manager: Manages things." (too vague, no context)
9. **Inconsistent Artifact Naming**: Using `doc1.md`, `report.md`, and `final-report.md` inconsistently
10. **Unclear Purpose**: "This recipe does stuff" (not descriptive, no context)

---

## Next Steps After Recipe Definition

After creating the recipe definition:
1. Verify all Quality Assurance Checklist items
2. Move recipe-definition.md to `recipes/<recipe-name>/artifacts/`
3. Ensure recipe-requirements.md is also in `recipes/<recipe-name>/artifacts/`
4. Proceed to persona generation (Step 4 in recipe-guide.md)

