# Troubleshooting Guide

This guide helps you resolve common issues when generating and executing orchestrations.

## Table of Contents

- [Orchestration Generation Issues](#orchestration-generation-issues)
- [File Location Problems](#file-location-problems)
- [Persona Execution Issues](#persona-execution-issues)
- [Validation Errors](#validation-errors)
- [Artifact Problems](#artifact-problems)
- [Getting Help](#getting-help)

---

## Orchestration Generation Issues

### Problem: Orchestration definition validation fails

**Symptoms**: 
- AI assistant reports validation errors when creating orchestration definition
- Persona names don't match between sections
- Missing required personas (Orchestrator, Analyst)

**Solutions**:
1. **Persona name mismatches**: Ensure persona names match exactly (case-sensitive) between the Personas section and Sequence section
   - Check: "Senior Architect" vs "Senior architect" (different capitalization)
   - Fix: Use consistent capitalization throughout

2. **Missing default personas**: Always include Orchestrator and Analyst unless explicitly excluded
   - Check: Review the Personas section for both personas
   - Fix: Add them if missing, or explicitly note their exclusion

3. **Unused personas**: Every persona in the Personas section must appear in at least one Sequence step
   - Check: Verify each persona is referenced in the Sequence
   - Fix: Either add the persona to a sequence step or remove it from Personas section

4. **Circular dependencies**: Steps must be in logical order
   - Check: Step 1 shouldn't need output from Step 5
   - Fix: Reorder steps so dependencies flow forward

**Prevention**: Use the Quality Assurance Checklist in `templates/orchestration-definition-template.md` before finalizing.

---

### Problem: Files remain in root directory after Step 3

**Symptoms**:
- `orchestration-requirements.md` or `orchestration-definition.md` still exist in root directory
- AI assistant reports files in wrong location

**Solutions**:
1. **Manual cleanup**: Delete files from root directory
   ```bash
   rm orchestration-requirements.md orchestration-definition.md
   ```

2. **Verify correct location**: Ensure files are in `orchestrations/<orchestration-name>/artifacts/`
   ```bash
   ls orchestrations/<orchestration-name>/artifacts/
   ```

3. **Re-run Step 3**: If files are missing from artifacts folder, move them manually
   ```bash
   mv orchestration-requirements.md orchestrations/<orchestration-name>/artifacts/
   mv orchestration-definition.md orchestrations/<orchestration-name>/artifacts/
   ```

**Prevention**: Always verify the cleanup checklist in Step 3 of `orchestration-guide.md` before proceeding.

---

## File Location Problems

### Problem: Persona can't find input files

**Symptoms**:
- AI assistant reports "file not found" when executing persona
- Persona references wrong file paths

**Solutions**:
1. **Check file paths**: All paths must be relative to orchestration directory, not root
   - ❌ Wrong: `../orchestration-definition.md` or `/orchestration-definition.md`
   - ✅ Correct: `artifacts/orchestration-definition.md`

2. **Verify file exists**: Check that the file actually exists in the artifacts folder
   ```bash
   ls orchestrations/<orchestration-name>/artifacts/
   ```

3. **Check file naming**: Ensure exact filename match (case-sensitive)
   - Check: `orchestration-definition.md` vs `Orchestration-Definition.md`
   - Fix: Use exact filename as specified in persona inputs

4. **Previous persona completion**: Ensure the previous persona has completed and generated the required artifact
   - Check: Look for the artifact file in `artifacts/` folder
   - Fix: Ask your LLM to re-execute the previous persona if artifact is missing

---

### Problem: Artifacts written to wrong location

**Symptoms**:
- Orchestrator or Analyst artifacts in wrong folder
- Standard persona artifacts in orchestration-analysis-report folder

**Solutions**:
1. **Orchestrator/Analyst artifacts**: Must go to `artifacts/orchestration-analysis-report/`
   - Check: Verify persona file specifies correct output path
   - Fix: Update persona file to use `artifacts/orchestration-analysis-report/<filename>.md`

2. **Standard persona artifacts**: Must go directly to `artifacts/`
   - Check: Verify persona file doesn't reference orchestration-analysis-report
   - Fix: Update persona file to use `artifacts/<filename>.md`

3. **Move misplaced files**: If files are in wrong location, move them
   ```bash
   # Move to correct location
   mv artifacts/wrong-file.md artifacts/orchestration-analysis-report/
   ```

---

## Orchestration Execution Issues

### Problem: Persona produces incomplete or low-quality output

**Note**: When we say "execute persona" or "re-execute persona", we mean asking your LLM to execute the persona's instructions, not running it manually.

**Symptoms**:
- Generated artifacts are vague or missing sections
- Persona doesn't follow instructions properly

**Solutions**:
1. **Provide more context**: Give the AI assistant more information about your specific use case
   - Include relevant background information
   - Provide examples of what you're looking for

2. **Check persona file**: Verify the persona file is complete and follows CRISPE format
   - Review: Does it have all required sections (Context, Role, Instructions, Style, Parameters, Examples)?
   - Fix: Regenerate persona file if incomplete

3. **Re-execute with clarification**: Ask your LLM to execute the persona again with specific instructions
   - Point out what was missing
   - Request specific improvements

4. **Review inputs**: Ensure all required input artifacts are present and complete
   - Check: Are previous personas' outputs complete?
   - Fix: Ask your LLM to re-execute previous personas if their outputs are incomplete

---

### Problem: Persona asks for information it should already have

**Symptoms**:
- Persona requests information that should be in input files
- Persona doesn't read input artifacts properly

**Solutions**:
1. **Verify input files**: Check that input artifacts exist and contain expected information
   ```bash
   cat orchestrations/<orchestration-name>/artifacts/<input-file>.md
   ```

2. **Explicitly reference inputs**: When asking your LLM to execute the orchestration, remind it to read the input files
   - "Please read artifacts/orchestration-definition.md first"
   - "Use the information from artifacts/api-analysis.md"

3. **Check persona instructions**: Verify persona file includes step to read input files
   - Review: First step should be "Read input files"
   - Fix: Regenerate persona file if missing (via orchestration-guide.md Step 4)

---

## Validation Errors

### Problem: Orchestration definition doesn't pass validation checklist

**Symptoms**:
- Quality Assurance Checklist items fail
- Inconsistent persona names or missing dependencies

**Solutions**:
1. **Use the checklist**: Go through every item in `templates/orchestration-definition-template.md` Quality Assurance Checklist
   - Completeness Checks
   - Consistency Checks
   - Logic and Dependency Checks
   - Clarity and Actionability Checks

2. **Common fixes**:
   - **Persona name mismatches**: Use find-and-replace to ensure exact matches
   - **Missing dependencies**: Add explicit artifact references in sequence steps
   - **Vague steps**: Make steps more specific with clear actions and outputs
   - **Circular dependencies**: Reorder steps to fix dependency chain

3. **Get AI assistant help**: Ask AI assistant to review orchestration definition against checklist
   - "Please validate this orchestration definition against the Quality Assurance Checklist"
   - "Identify any validation errors in this orchestration definition"

---

### Problem: Persona generation validation fails

**Symptoms**:
- Persona files don't match orchestration definition
- Missing personas or incorrect numbering

**Solutions**:
1. **Verify orchestration definition**: Ensure orchestration definition is complete and valid first
   - Check: All personas listed in Personas section
   - Check: All personas appear in Sequence steps

2. **Check persona numbering**: Personas should be numbered by sequence order, not alphabetically
   - Review: First persona in sequence should be 01, second should be 02, etc.
   - Fix: Renumber persona files if incorrect

3. **Verify persona completeness**: Each persona file should have:
   - Front-matter block (Persona Name, Orchestration Name, Step #, Goal, Inputs, Outputs)
   - All CRISPE sections (Context, Role, Instructions, Style, Parameters, Examples)
   - Definition of Done checklist

---

## Artifact Problems

### Problem: Artifact is missing expected content

**Symptoms**:
- Generated artifact is incomplete
- Missing sections that should be present

**Solutions**:
1. **Check Definition of Done**: Review the persona's Definition of Done checklist
   - Verify: Does artifact meet all checklist items?
   - Fix: Ask your LLM to re-execute the persona if items are missing

2. **Review persona examples**: Compare generated artifact to example in persona file
   - Check: Does it match the expected structure?
   - Fix: Point out missing sections when asking LLM to re-execute

3. **Check inputs**: Ensure previous artifacts contain necessary information
   - Review: Are input artifacts complete?
   - Fix: Ask your LLM to re-execute previous personas if inputs are incomplete

---

### Problem: Artifacts have inconsistent formatting

**Symptoms**:
- Different artifacts use different markdown styles
- Inconsistent section headings or structure

**Solutions**:
1. **Use style guide**: If Documentation Architect created a style guide, reference it
   - Check: `artifacts/documentation-structure.md` or `artifacts/style-guide.md`
   - Fix: Ask your LLM to re-execute personas with style guide reference

2. **Standardize manually**: If style guide doesn't exist, create one and ask LLM to re-execute
   - Create: `artifacts/style-guide.md` with formatting rules
   - Re-execute: Ask your LLM to execute the orchestration again with style guide reference

3. **Post-processing**: Manually standardize formatting after generation
   - Use find-and-replace for common inconsistencies
   - Apply consistent heading levels (##, ###, etc.)

---

## Getting Help

### When to Consult This Guide

- File location or path issues
- Validation errors
- Persona execution problems
- Artifact quality issues

### Additional Resources

- **Orchestration Guide**: `orchestration-guide.md` - Step-by-step process for generating orchestrations
- **Templates**: `templates/` - Reference templates for orchestration definitions and personas
- **Project Structure**: `docs/project-structure-reference.md` - Directory structure documentation
- **Demo Orchestration**: `docs/demo-orchestration/java-and-spring-boot-code-review/` - Complete working example orchestration

### Still Having Issues?

1. **Review the demo orchestration**: Check `docs/demo-orchestration/java-and-spring-boot-code-review/` for reference
2. **Check validation checklists**: Use Quality Assurance Checklists in templates
3. **Verify file structure**: Compare your structure to project structure reference
4. **Re-read instructions**: Review `orchestration-guide.md` for the specific step you're on

---

## Quick Reference: Common Commands

```bash
# Check if files are in root (should NOT exist)
ls orchestration-requirements.md orchestration-definition.md

# Verify orchestration structure
ls -R orchestrations/<orchestration-name>/

# Check artifacts folder
ls orchestrations/<orchestration-name>/artifacts/

# Check persona files
ls orchestrations/<orchestration-name>/personas/

# Verify analysis reports
ls orchestrations/<orchestration-name>/artifacts/orchestration-analysis-report/
```

---

**Last Updated**: Generated as part of medium-priority improvements

