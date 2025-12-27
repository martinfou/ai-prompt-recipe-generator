# Validation Guide

This guide provides clear instructions for validating orchestration definitions and persona files to ensure quality and completeness.

## Overview

Validation ensures that:
- Orchestration definitions are complete and consistent
- Organization schemas are valid and complete
- Persona files match orchestration definitions
- Dependencies are correctly specified
- File locations follow project conventions

**Note**: This validation guide applies to orchestrations in both:
- `orchestrations/<orchestration-name>/` - Production/user-generated orchestrations
- `docs/demo-orchestration/java-and-spring-boot-code-review/` - Demo orchestration (complete working example)

## Orchestration Definition Validation

### Step-by-Step Validation Process

1. **Read the orchestration definition**: Open `orchestrations/<orchestration-name>/artifacts/orchestration-definition.md` or `docs/demo-orchestration/java-and-spring-boot-code-review/artifacts/orchestration-definition.md`

2. **Use the Quality Assurance Checklist**: Follow the checklist in `templates/orchestration-definition-template.md` (Section: Quality Assurance Checklist)

3. **Manual Validation Steps**:

#### Completeness Checks

```bash
# Verify orchestration definition exists
test -f orchestrations/<orchestration-name>/artifacts/orchestration-definition.md && echo "✓ Orchestration definition exists" || echo "✗ Missing orchestration definition"

# Verify requirements exist
test -f orchestrations/<orchestration-name>/artifacts/requirements.md && echo "✓ Requirements exist" || echo "✗ Missing requirements"
```

**Checklist**:
- [ ] Orchestration name is present and descriptive (3-10 words)
- [ ] Purpose section has at least 2-3 sentences
- [ ] Personas section has at least 3 personas (typically 5-12)
- [ ] Sequence section has at least 4 steps (typically 4-15)
- [ ] Orchestrator persona is included (unless explicitly excluded)
- [ ] Analyst persona is included (unless explicitly excluded)

#### Consistency Checks

**Persona Name Matching**:
```bash
# Extract persona names from Personas section
grep -E "^[A-Z][a-zA-Z ]+:" orchestrations/<orchestration-name>/artifacts/orchestration-definition.md | sed 's/:.*//' > /tmp/personas.txt

# Extract persona names from Sequence section
grep -E "^[0-9]+\." orchestrations/<orchestration-name>/artifacts/orchestration-definition.md | grep -oE "[A-Z][a-zA-Z ]+" | sort -u > /tmp/sequence-personas.txt

# Compare (manual review needed)
echo "Personas in Personas section:"
cat /tmp/personas.txt
echo "Personas in Sequence section:"
cat /tmp/sequence-personas.txt
```

**Checklist**:
- [ ] All persona names in Sequence section match Personas section exactly (case-sensitive)
- [ ] Persona names use consistent capitalization throughout
- [ ] All personas listed in Personas section are referenced in at least one sequence step
- [ ] Orchestration name matches the intended directory name (when slugified)

#### Logic and Dependency Checks

**Checklist**:
- [ ] Sequence steps are in logical dependency order
- [ ] First steps don't require artifacts that don't exist
- [ ] Later steps can clearly identify their input artifacts
- [ ] Orchestrator step comes after other personas have produced artifacts
- [ ] Analyst step comes after all other personas have completed
- [ ] No circular dependencies between steps
- [ ] Steps are mutually exclusive or clearly sequential

**Manual Review Process**:
1. Read sequence steps in order
2. For each step, identify:
   - What artifacts it needs as input
   - What artifacts it produces as output
3. Verify that:
   - Input artifacts are produced by earlier steps
   - Output artifacts are referenced by later steps (or are final deliverables)

#### Clarity and Actionability Checks

**Checklist**:
- [ ] Each sequence step clearly identifies the executing persona
- [ ] Each sequence step describes a specific, actionable activity
- [ ] Persona role definitions are specific (not generic)
- [ ] Purpose is clear and specific enough to understand scope
- [ ] Steps are written in active voice where possible

#### File Structure Checks

**Checklist**:
- [ ] Orchestration name is suitable for directory naming (no special characters)
- [ ] References to artifacts use consistent naming (kebab-case, descriptive)
- [ ] Orchestrator and Analyst artifacts reference `orchestration-analysis-report/` folder
- [ ] Compiler persona is included as final step (if applicable)
- [ ] Compiler artifacts reference `final-product/` folder

### Validation Script (Manual Process)

Since automated validation isn't implemented, follow this manual process:

1. **Open orchestration definition** in your editor
2. **Create a validation checklist** by copying the Quality Assurance Checklist from `templates/orchestration-definition-template.md`
3. **Go through each item** systematically:
   - Read the relevant section
   - Check if the requirement is met
   - Mark as complete or note the issue
4. **Fix any issues** found
5. **Re-validate** until all items pass

### Common Validation Errors and Fixes

| Error | How to Identify | How to Fix |
|-------|----------------|------------|
| Persona name mismatch | Compare names in Personas vs Sequence sections | Use find-and-replace to standardize |
| Missing Orchestrator | Check Personas section | Add Orchestrator persona definition |
| Circular dependency | Step 1 needs Step 5 output, Step 5 needs Step 1 output | Reorder steps to fix dependency chain |
| Vague step description | Step says "Do analysis" without specifics | Add specific actions and output artifacts |
| Unused persona | Persona in Personas section but not in Sequence | Either add to sequence or remove from Personas |
| Missing artifact reference | Step needs artifact but doesn't specify which | Add explicit artifact name to step description |

## Persona File Validation

### Validation Checklist for Persona Files

For each persona file in `orchestrations/<orchestration-name>/personas/`:

#### File Structure

- [ ] File follows naming convention: `NN-persona-slug.md` (e.g., `01-api-analyst.md`)
- [ ] Numbering matches sequence order (first persona in sequence = 01)
- [ ] Persona slug matches persona name (lowercase, hyphens for spaces)

#### Front-Matter Block

- [ ] **Persona Name**: Matches exactly from orchestration definition (case-sensitive)
- [ ] **Orchestration Name**: Matches orchestration name from orchestration definition
- [ ] **Orchestration Step #**: Matches step number where persona first appears
- [ ] **Primary Goal**: 1-2 sentence summary
- [ ] **Inputs**: Lists all required input files with descriptions
- [ ] **Outputs**: Lists all output files with descriptions (correct paths)

#### CRISPE Sections

- [ ] **Context**: 2-4 sentences describing persona's role in orchestration
- [ ] **Role**: 2-4 sentences defining expertise and responsibilities
- [ ] **Instructions**: Numbered, actionable steps including:
  - Step 1: "Read input files" (lists files)
  - Steps for creating each output artifact
  - Definition of Done checklist at end
- [ ] **Style**: 4-6 bullet points defining tone and formatting
- [ ] **Parameters**: Lists constraints, requirements, file paths, defaults
- [ ] **Examples**: Shows example input and output structure

#### File Location Compliance

- [ ] No references to root directory paths (`../orchestration-definition.md`, `/orchestration-definition.md`)
- [ ] All file references use `artifacts/` relative paths
- [ ] Orchestrator/Analyst outputs use `artifacts/orchestration-analysis-report/` path
- [ ] Compiler outputs use `artifacts/final-product/` path
- [ ] Standard persona outputs use `artifacts/` path or organization schema paths (if schema exists)
- [ ] Organization schema is referenced when determining output paths (if schema exists)

### Validation Process for Persona Files

1. **Count personas**: Verify number of persona files matches number in orchestration definition
   ```bash
   # Count persona files (for orchestrations in orchestrations/ directory)
   ls orchestrations/<orchestration-name>/personas/*.md | wc -l
   
   # Count persona files (for demo orchestration)
   ls docs/demo-orchestration/java-and-spring-boot-code-review/personas/*.md | wc -l
   
   # Count personas in orchestration definition
   grep -c "^[A-Z]" orchestrations/<orchestration-name>/artifacts/orchestration-definition.md
   # or for demo orchestration:
   grep -c "^[A-Z]" docs/demo-orchestration/java-and-spring-boot-code-review/artifacts/orchestration-definition.md
   ```

2. **Verify numbering**: Check that personas are numbered by sequence order
   - First persona in sequence should be `01-`
   - Second persona in sequence should be `02-`
   - etc.

3. **Check front-matter**: For each persona file:
   - Verify Persona Name matches orchestration definition exactly
   - Verify Inputs list matches what's available from previous steps
   - Verify Outputs use correct paths

4. **Review CRISPE sections**: Ensure all sections are present and complete

5. **Verify file paths**: Check that all file references use correct relative paths

## Automated Validation (Future Enhancement)

While automated validation scripts are not yet implemented, you can use these commands to help with validation:

### Check File Locations

```bash
# Verify no orchestration files in root
if [ -f orchestration-requirements.md ] || [ -f orchestration-definition.md ]; then
  echo "✗ ERROR: Orchestration files found in root directory"
  exit 1
else
  echo "✓ Root directory is clean"
fi

# Verify orchestration structure
if [ ! -d "orchestrations/<orchestration-name>/artifacts" ]; then
  echo "✗ ERROR: Artifacts directory missing"
  exit 1
else
  echo "✓ Artifacts directory exists"
fi

# Verify required files exist
if [ ! -f "orchestrations/<orchestration-name>/artifacts/orchestration-definition.md" ]; then
  echo "✗ ERROR: orchestration-definition.md missing"
  exit 1
else
  echo "✓ orchestration-definition.md exists"
fi
```

### Extract Persona Names

```bash
# Extract personas from Personas section
grep -E "^[A-Z][a-zA-Z ]+:" orchestrations/<orchestration-name>/artifacts/orchestration-definition.md | sed 's/:.*//' | sort

# Extract personas from Sequence section
grep -E "^[0-9]+\." orchestrations/<orchestration-name>/artifacts/orchestration-definition.md | grep -oE "[A-Z][a-zA-Z ]+" | sort -u
```

## Validation Workflow

### Before Generating Personas

1. ✅ Validate orchestration definition using Quality Assurance Checklist
2. ✅ Validate organization schema (if created in Step 2.6)
3. ✅ Fix any validation errors
4. ✅ Verify orchestration definition is complete

### After Generating Personas

1. ✅ Validate persona files using Persona File Validation Checklist
2. ✅ Verify persona count matches orchestration definition
3. ✅ Check file paths and naming conventions
4. ✅ Review front-matter for accuracy

### Before Executing Orchestration

1. ✅ Final validation of orchestration definition
2. ✅ Final validation of persona files
3. ✅ Verify all input files exist for first persona
4. ✅ Check directory structure is correct

## Getting Help

If validation fails and you're unsure how to fix it:

1. **Review the demo orchestration**: `docs/demo-orchestration/java-and-spring-boot-code-review/` - Complete working example with all personas
3. **Check troubleshooting guide**: `docs/troubleshooting.md`
4. **Review templates**: `templates/orchestration-definition-template.md` and `templates/persona-template.md`
5. **Use Quality Assurance Checklists**: They're designed to catch common issues

---

**Note**: This validation guide provides manual processes. Automated validation scripts may be added in the future to streamline this process.

