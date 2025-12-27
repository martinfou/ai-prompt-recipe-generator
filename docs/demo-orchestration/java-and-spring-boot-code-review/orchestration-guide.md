# Orchestration Guide - Java and Spring Boot Code Review

## Overview

This guide provides instructions for an LLM to execute the Java and Spring Boot Code Review orchestration. The orchestration consists of 4 sequential steps executed by different personas. You must execute all steps in order, ensuring each persona completes their work before proceeding to the next step.

## Orchestration Structure

- **Orchestration Name**: Java and Spring Boot Code Review
- **Total Steps**: 4
- **Artifacts Location**: `artifacts/` folder (at the same level as `personas/`)
- **Special Artifacts Location**: `artifacts/orchestration-analysis-report/` subfolder (for Orchestrator and Analyst outputs)

## Execution Instructions

### Prerequisites

Before starting execution, verify:
1. You are in the orchestration directory: `orchestrations/java-and-spring-boot-code-review/`
2. The following files exist:
   - `artifacts/orchestration-definition.md`
   - `artifacts/orchestration-requirements.md`
   - `personas/01-code-quality-reviewer.md`
   - `personas/02-spring-boot-specialist.md`
   - `personas/03-orchestration-manager.md`
   - `personas/04-orchestration-analyst.md`
3. The `artifacts/` directory exists
4. The `artifacts/orchestration-analysis-report/` subdirectory exists (create it if it doesn't)

### Step 1: Execute Code Quality Reviewer

**Persona**: Code Quality Reviewer  
**Persona File**: `personas/01-code-quality-reviewer.md`  
**Expected Output**: `artifacts/code-quality-review.md`

**Instructions**:
1. Read the persona file: `personas/01-code-quality-reviewer.md`
2. Read the required input files:
   - `artifacts/orchestration-definition.md`
   - `artifacts/orchestration-requirements.md`
3. Execute the persona's instructions as specified in the persona file
4. Analyze the Java codebase for code quality, SOLID principles, design patterns, and maintainability
5. Create the output artifact: `artifacts/code-quality-review.md`
6. Ensure the artifact includes:
   - Executive Summary
   - Code Quality Metrics
   - Findings by Category (Coding Standards, SOLID Principles, Design Patterns, Code Smells, Maintainability)
   - Detailed Findings with file references
   - Recommendations
   - Best Practices Suggestions

**Verification**: Before proceeding, verify that `artifacts/code-quality-review.md` exists and contains comprehensive code quality analysis.

### Step 2: Execute Spring Boot Specialist

**Persona**: Spring Boot Specialist  
**Persona File**: `personas/02-spring-boot-specialist.md`  
**Expected Output**: `artifacts/spring-boot-review.md`

**Instructions**:
1. Read the persona file: `personas/02-spring-boot-specialist.md`
2. Read the required input files:
   - `artifacts/orchestration-definition.md`
   - `artifacts/orchestration-requirements.md`
3. Execute the persona's instructions as specified in the persona file
4. Analyze Spring Boot-specific implementations:
   - Dependency injection patterns
   - Configuration management
   - Annotation usage
   - Spring Boot conventions
   - Actuator and monitoring setup
   - Data access patterns
5. Create the output artifact: `artifacts/spring-boot-review.md`
6. Ensure the artifact includes:
   - Executive Summary
   - Spring Boot Version and Dependencies
   - Findings by Category (Dependency Injection, Configuration, Annotations, Conventions, Actuator, Data Access, Security)
   - Detailed Findings with file references
   - Best Practices Recommendations
   - Framework Optimization Opportunities

**Verification**: Before proceeding, verify that `artifacts/spring-boot-review.md` exists and contains comprehensive Spring Boot analysis.

### Step 3: Execute Orchestrator

**Persona**: Orchestrator  
**Persona File**: `personas/03-orchestration-manager.md`  
**Expected Outputs**: 
- `artifacts/orchestration-analysis-report/project-summary.md`
- `artifacts/orchestration-analysis-report/status-dashboard.md`

**Instructions**:
1. Read the persona file: `personas/03-orchestration-manager.md`
2. Read the required input files:
   - `artifacts/orchestration-definition.md`
   - `artifacts/code-quality-review.md` (from Step 1)
   - `artifacts/spring-boot-review.md` (from Step 2)
3. Execute the persona's instructions as specified in the persona file
4. Verify completion status of previous personas (Steps 1 and 2)
5. Extract key findings from both review reports
6. Create the project summary: `artifacts/orchestration-analysis-report/project-summary.md`
   - Include: Executive Overview, Overall Assessment, Key Findings Summary, Critical Issues, High-Priority Recommendations, Quality Metrics Summary, Next Steps
7. Create the status dashboard: `artifacts/orchestration-analysis-report/status-dashboard.md`
   - Include: Orchestration Progress Overview, Persona Completion Status, Artifact Status, Timeline Tracking, Blockers, Overall Orchestration Health

**Verification**: Before proceeding, verify that both output artifacts exist in `artifacts/orchestration-analysis-report/`:
- `artifacts/orchestration-analysis-report/project-summary.md`
- `artifacts/orchestration-analysis-report/status-dashboard.md`

### Step 4: Execute Analyst

**Persona**: Analyst  
**Persona File**: `personas/04-orchestration-analyst.md`  
**Expected Outputs**:
- `artifacts/orchestration-analysis-report/gap-analysis.md`
- `artifacts/orchestration-analysis-report/quality-metrics.md`
- `artifacts/orchestration-analysis-report/risk-assessment.md`
- `artifacts/orchestration-analysis-report/prioritized-recommendations.md`

**Instructions**:
1. Read the persona file: `personas/04-orchestration-analyst.md`
2. Read ALL required input files:
   - `artifacts/orchestration-definition.md`
   - `artifacts/orchestration-requirements.md`
   - `artifacts/code-quality-review.md` (from Step 1)
   - `artifacts/spring-boot-review.md` (from Step 2)
   - `artifacts/orchestration-analysis-report/project-summary.md` (from Step 3)
   - `artifacts/orchestration-analysis-report/status-dashboard.md` (from Step 3)
3. Execute the persona's instructions as specified in the persona file
4. Perform comprehensive analysis:
   - Identify contradictions and inconsistencies across artifacts
   - Identify trends and insights
   - Perform gap analysis (compare requirements vs actual coverage)
   - Create quality metrics
   - Generate risk assessment
   - Create prioritized recommendations
5. Create all four output artifacts in `artifacts/orchestration-analysis-report/`:
   - `artifacts/orchestration-analysis-report/gap-analysis.md` - Gap analysis identifying missing review areas
   - `artifacts/orchestration-analysis-report/quality-metrics.md` - Quality metrics and completeness scoring
   - `artifacts/orchestration-analysis-report/risk-assessment.md` - Risk assessment with mitigation strategies
   - `artifacts/orchestration-analysis-report/prioritized-recommendations.md` - Prioritized recommendations with implementation roadmaps

**Verification**: Verify that all four output artifacts exist in `artifacts/orchestration-analysis-report/`:
- `artifacts/orchestration-analysis-report/gap-analysis.md`
- `artifacts/orchestration-analysis-report/quality-metrics.md`
- `artifacts/orchestration-analysis-report/risk-assessment.md`
- `artifacts/orchestration-analysis-report/prioritized-recommendations.md`

## Execution Rules

1. **Sequential Execution**: You MUST execute steps in order (1 → 2 → 3 → 4). Do not skip steps or execute them out of order.

2. **Complete Each Step**: Each step must be fully completed before proceeding to the next step. Verify outputs exist before moving on.

3. **Read Persona Files**: For each step, read the corresponding persona file completely and follow its instructions precisely.

4. **Read Input Files**: Always read the required input files specified in each persona file before executing the persona's tasks.

5. **Output Location**: 
   - Standard personas (Code Quality Reviewer, Spring Boot Specialist): Write outputs to `artifacts/` folder
   - Orchestrator and Analyst: Write outputs to `artifacts/orchestration-analysis-report/` subfolder

6. **File Paths**: Always use relative paths from the orchestration directory. Never use absolute paths or root-relative paths.

7. **Artifact Quality**: Ensure all artifacts are comprehensive, well-structured, and contain the expected content as specified in persona files.

8. **No User Interaction**: Execute all steps automatically without asking the user for input unless explicitly required by a persona (e.g., asking questions as part of the persona's instructions).

## Final Verification

After completing all 4 steps, verify the complete artifact structure:

```
artifacts/
├── orchestration-definition.md
├── orchestration-requirements.md
├── code-quality-review.md
├── spring-boot-review.md
└── orchestration-analysis-report/
    ├── project-summary.md
    ├── status-dashboard.md
    ├── gap-analysis.md
    ├── quality-metrics.md
    ├── risk-assessment.md
    └── prioritized-recommendations.md
```

## User Instructions

**For Users**: To execute this orchestration, ask your LLM to "Execute the orchestration execution guide in `orchestrations/java-and-spring-boot-code-review/orchestration-execution-guide.md`". The LLM will automatically execute all personas in the correct sequence and generate all required artifacts. You do not need to manually run each persona - the execution guide handles the complete workflow.

## Troubleshooting

If execution fails at any step:

1. **Check Input Files**: Verify that all required input files for the current step exist
2. **Check Previous Steps**: Ensure all previous steps completed successfully and produced their outputs
3. **Read Persona File**: Re-read the persona file to ensure you understand all requirements
4. **Verify Output Location**: Ensure you're writing to the correct directory (`artifacts/` or `artifacts/orchestration-analysis-report/`)
5. **Check File Paths**: Verify all file paths are relative to the orchestration directory

## Notes

- This orchestration assumes you have access to the Java and Spring Boot codebase to review
- The orchestration focuses on code quality and Spring Boot best practices
- Security, performance, testing, and other areas may be identified as gaps in the gap analysis
- All artifacts are markdown files for easy version control and readability

