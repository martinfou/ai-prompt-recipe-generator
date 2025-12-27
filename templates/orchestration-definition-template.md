# Orchestration Definition Questions (Enhanced Version)

This document defines the required questions and structure for creating an orchestration definition. When generating an orchestration, answer these questions in the specified order and format.

**CRITICAL: Before finalizing the orchestration definition, verify all validation rules in the "Quality Assurance Checklist" section below.**

---

## Question Sequence

Questions must be answered in the following order:

### 1. Orchestration Name

**Field**: `name`  
**Type**: String  
**Description**: The name of the orchestration  
**Format**: 
- Plain text, descriptive name
- Should be concise but informative (3-10 words)
- Use title case (e.g., "Microservice Architecture Review")
- Avoid special characters except hyphens and spaces

**Validation Rules**:
- ✅ Must not be empty
- ✅ Must be unique within the orchestrations directory
- ✅ Must be suitable for use as a directory name (will be slugified: lowercase, spaces→hyphens)

**Example**: "Microservice Architecture Review"

**Anti-examples** (what to avoid):
- ❌ "Orchestration" (too generic)
- ❌ "My orchestration for doing stuff" (too vague)
- ❌ "Orchestration_#1" (special characters, not descriptive)

---

### 2. Purpose

**Field**: `purpose`  
**Type**: String (paragraph)  
**Description**: A clear, comprehensive explanation of what the orchestration accomplishes and why it exists  

**Format Requirements**:
- Minimum 2-3 sentences, maximum 2-3 paragraphs
- Should answer: What problem does this solve? Who benefits? What outcome is expected?
- Must align with the orchestration name
- Should reference key personas or domains involved

**Validation Rules**:
- ✅ Must clearly state the orchestration's objective
- ✅ Must explain the "why" (not just the "what")
- ✅ Must be specific enough that a reader understands the scope
- ✅ Must not contradict information in requirements.md

**Example**: "This orchestration helps teams analyze and document microservice boundaries, dependencies, and integration points to ensure proper service separation and identify potential architectural issues. It produces comprehensive documentation that enables informed decisions about service decomposition and integration strategies."

**Anti-examples**:
- ❌ "This orchestration does stuff." (too vague)
- ❌ "An orchestration." (not descriptive)
- ❌ Very long paragraph without clear structure (hard to parse)

---

### 3. Personas

**Field**: `personas`  
**Type**: Array of objects  
**Description**: List of personas/roles used in the orchestration, each with a role definition  

**Format Requirements**:
Each persona entry must include:
- **Persona name**: Clear, professional role name (e.g., "Senior Architect", "Medical & Medication Advisor")
- **Role definition**: 2-4 sentences describing:
  1. Their primary responsibilities in this orchestration
  2. Their perspective or expertise area
  3. Key deliverables or artifacts they produce (if applicable)
  4. Their position in the orchestration (early/late stage, coordination, etc.)

**Critical Requirements**:
- ✅ **Must include** "Orchestrator" persona (if not explicitly excluded by user)
- ✅ **Must include** "Analyst" persona (if not explicitly excluded by user)
- ✅ Each persona name must be unique within the orchestration
- ✅ Persona names must match exactly how they appear in sequence steps (case-sensitive)
- ✅ Minimum 3 personas, typically 5-12 personas
- ✅ Each persona should have distinct responsibilities (avoid overlap)
- ✅ Personas mentioned in sequence steps must be defined here

**Format Template**:
```
<Persona Name>: <Primary responsibility>. <Expertise/perspective>. <Key deliverables or position in orchestration>.
```

**Example**:
```
Orchestrator: Assures all personas complete their work successfully. Tracks completion status and deadlines. Creates summary reports and status dashboards. Coordinates communication between personas. Generates artifacts in the orchestration-analysis-report folder.

Senior Architect: Analyzes service boundaries, dependencies, and how this fits the broader system. Focuses on architectural patterns, integration points, and long-term maintainability. Produces architecture review reports and dependency maps.
```

**Validation Checklist for Personas**:
- [ ] All personas from orchestration-requirements.md are represented
- [ ] Orchestrator and Analyst are included (unless explicitly excluded)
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
**Description**: Numbered steps that define the execution order of the orchestration  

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
- ✅ Orchestrator typically appears in later steps (coordination role)
- ✅ Analyst typically appears in final steps (analysis role)

**Example**:
```
1. Senior Architect reviews existing service documentation and analyzes current architecture - Reviews existing service documentation and codebase structure. Produces architecture analysis document.

2. Senior Architect maps service boundaries and dependencies - Creates dependency maps based on analysis, identifying service boundaries and integration points. Produces service boundary diagram and dependency graph.

3. Technical Writer generates architecture review report - Compiles findings from previous steps into comprehensive documentation. Produces architecture-review-report.md.

4. Orchestrator compiles summary report and status dashboard - Reviews all artifacts, creates executive summary, and tracks completion status. Produces project-summary.md and status-dashboard.md in orchestration-analysis-report folder.

5. Analyst performs gap analysis and quality assessment - Analyzes all artifacts for contradictions, missing elements, and quality issues. Produces gap-analysis.md and quality-metrics.md in orchestration-analysis-report folder.
```

**Validation Checklist for Sequence**:
- [ ] Steps are numbered sequentially starting from 1
- [ ] Every step explicitly references at least one persona
- [ ] All referenced personas exist in the Personas section (exact name match, case-sensitive)
- [ ] Steps are in logical dependency order
- [ ] Later steps that need earlier artifacts can clearly identify them
- [ ] Orchestrator step appears (typically near end)
- [ ] Analyst step appears (typically at end)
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
- ✅ First steps in sequence should not require input artifacts (or only require orchestration-requirements.md)
- ✅ Each step should produce at least one identifiable artifact
- ✅ Steps should reference input artifacts by name when needed
- ✅ Artifact names should be consistent and follow naming conventions:
  - Use kebab-case (lowercase with hyphens)
  - Use descriptive names (e.g., `architecture-analysis.md`, not `doc1.md`)
  - Include file extensions (.md, .json, etc.)
  - Orchestrator and Analyst artifacts go in `orchestration-analysis-report/` subfolder
  - Compiler artifacts go in `final-product/` subfolder

**Example Validation**:
- Step 1: Inputs: `orchestration-requirements.md` → Outputs: `architecture-analysis.md`
- Step 2: Inputs: `architecture-analysis.md` → Outputs: `service-boundaries.md`, `dependency-graph.md`
- Step 3: Inputs: `architecture-analysis.md`, `service-boundaries.md` → Outputs: `review-report.md`
- Step 4 (RM): Inputs: all previous artifacts → Outputs: `orchestration-analysis-report/project-summary.md`
- Step 5 (Analyst): Inputs: all previous artifacts → Outputs: `orchestration-analysis-report/gap-analysis.md`
- Step 6 (Compiler): Inputs: all previous artifacts → Outputs: `final-product/complete-report.md`

---

### 5.5. Artifact Organization Preferences (Optional)

**Field**: `artifact_organization`  
**Type**: String/Object  
**Description**: User preferences for how artifacts should be organized (handled in Step 2.6, documented here for reference)

**Format**: This section is optional and will be handled separately in Step 2.6. If the user has already specified preferences, document them here. Otherwise, this can be left empty and will be filled during Step 2.6.

**Options**:
- **By Persona**: Organize artifacts by the persona that created them
- **By Category**: Organize artifacts by type/category (reviews, analysis, summaries)
- **By Phase**: Organize artifacts by execution phase
- **Custom**: User-defined organization structure

**Default**: Flat structure (all artifacts in `artifacts/` except Orchestrator/Analyst in `orchestration-analysis-report/`)

---

### 5.6. Final Product Preferences (Optional)

**Field**: `final_product_preferences`  
**Type**: Object  
**Description**: User preferences for the Compiler persona's final product output

**Format**: Optional preferences that guide the Compiler persona. If not specified, defaults will be used.

**Fields**:
- **Target Audience**: Executive, Technical, Developer, Mixed (default: Technical)
- **Tone**: Professional, Casual, Formal, Technical (default: Professional)
- **Language Level**: Executive Summary, Technical Deep-Dive, Developer-Focused (default: Technical)
- **Structure**: Single Document, Multi-Document, Website Structure, Presentation Format (default: Multi-Document)

**Example**:
```
Final Product Preferences:
- Target Audience: Executive
- Tone: Professional
- Language Level: Executive Summary
- Structure: Single Document
```

**Note**: These preferences are optional. If not specified, the Compiler will use sensible defaults based on the orchestration type.

---

### 6. Move Requirements to Artifacts Folder

**Field**: `requirements_location`  
**Type**: File operation  
**Description**: Move the `requirements.md` file to the artifacts folder in the newly created orchestration folder  

**Format**: Move `requirements.md` from the root directory to the artifacts folder (e.g., `<orchestration-name>/artifacts/requirements.md`)  

**Example**: For an orchestration named "feature-request-acceptance", move `requirements.md` to `feature-request-acceptance/artifacts/requirements.md`

**Critical Requirements**:
- ✅ Must be moved (not copied) - original file deleted from root
- ✅ Must verify file doesn't exist at root after move
- ✅ File path must be exactly `orchestrations/<orchestration-name>/artifacts/requirements.md`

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

When generating a orchestration definition file (e.g., `orchestration-definition.md`), structure it as follows:

```markdown
# <Orchestration Name>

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

## Artifact Organization (Optional)

<Organization preference if specified, otherwise will be defined in Step 2.6>

## Final Product Preferences (Optional)

- Target Audience: <audience type>
- Tone: <tone preference>
- Language Level: <language level>
- Structure: <structure preference>
```

**Formatting Requirements**:
- Use markdown headers (# for title, ## for sections)
- Use numbered lists (1., 2., 3.) for sequence
- Use consistent capitalization for persona names
- Use periods to end persona definitions
- Keep lines under 120 characters where possible for readability

---

## Quality Assurance Checklist

**CRITICAL: Before finalizing the orchestration definition, verify ALL items below:**

### Completeness Checks
- [ ] Orchestration name is present and descriptive
- [ ] Purpose section has at least 2-3 sentences
- [ ] Personas section has at least 3 personas (typically 5-12)
- [ ] Sequence section has at least 4 steps (typically 4-15)
- [ ] Orchestrator persona is included (unless explicitly excluded)
- [ ] Analyst persona is included (unless explicitly excluded)

### Consistency Checks
- [ ] All persona names in Sequence section match Personas section exactly (case-sensitive)
- [ ] Persona names use consistent capitalization throughout
- [ ] All personas listed in Personas section are referenced in at least one sequence step
- [ ] Orchestration name matches the intended directory name (when slugified)
- [ ] Purpose aligns with requirements.md content

### Logic and Dependency Checks
- [ ] Sequence steps are in logical dependency order
- [ ] First steps don't require artifacts that don't exist
- [ ] Later steps can clearly identify their input artifacts
- [ ] Orchestrator step comes after other personas have produced artifacts
- [ ] Analyst step comes after all other personas have completed
- [ ] No circular dependencies between steps
- [ ] Steps are mutually exclusive or clearly sequential

### Clarity and Actionability Checks
- [ ] Each sequence step clearly identifies the executing persona
- [ ] Each sequence step describes a specific, actionable activity
- [ ] Persona role definitions are specific (not generic)
- [ ] Purpose is clear and specific enough to understand scope
- [ ] Steps are written in active voice where possible

### File Structure Checks
- [ ] Orchestration name is suitable for directory naming (no special characters)
- [ ] References to artifacts use consistent naming (kebab-case, descriptive)
- [ ] Orchestrator and Analyst artifacts reference `orchestration-analysis-report/` folder

### Cross-Reference with Requirements
- [ ] All personas from requirements.md are represented
- [ ] Orchestration purpose aligns with requirements description
- [ ] Any specific requirements (e.g., "10 yes/no questions") are preserved

---

## Common Errors to Avoid

1. **Persona Name Mismatches**: Referencing "Senior architect" in sequence but "Senior Architect" in personas section
2. **Missing Dependencies**: Step 5 needs artifact from Step 3, but Step 3 doesn't produce that artifact
3. **Vague Steps**: "Do analysis" instead of "Senior Architect analyzes service boundaries and creates architecture-analysis.md"
4. **Duplicate Personas**: Listing the same persona twice with different names
5. **Missing Default Personas**: Forgetting to include Orchestrator or Analyst
6. **Circular Dependencies**: Step 1 needs output from Step 5, but Step 5 needs output from Step 1
7. **Unused Personas**: Defining personas that are never referenced in sequence steps
8. **Incomplete Role Definitions**: "Manager: Manages things." (too vague, no context)
9. **Inconsistent Artifact Naming**: Using `doc1.md`, `report.md`, and `final-report.md` inconsistently
10. **Unclear Purpose**: "This orchestration does stuff" (not descriptive, no context)

---

## Next Steps After Orchestration Definition

After creating the orchestration definition:
1. Verify all Quality Assurance Checklist items
2. Move orchestration-definition.md to `orchestrations/<orchestration-name>/artifacts/`
3. Ensure requirements.md is also in `orchestrations/<orchestration-name>/artifacts/`
4. Proceed to persona generation (Step 4 in orchestration-guide.md)

