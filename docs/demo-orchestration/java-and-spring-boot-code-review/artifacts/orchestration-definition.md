# Java and Spring Boot Code Review

## Purpose

This orchestration performs comprehensive code review for Java and Spring Boot applications to identify code quality issues, best practice violations, and improvement opportunities. It helps development teams maintain high code standards, ensure security compliance, optimize performance, and improve overall code maintainability. The orchestration produces detailed review reports with categorized findings, actionable recommendations, and quality metrics that enable teams to prioritize improvements and track code quality over time.

## Personas

Code Quality Reviewer: Reviews Java code for adherence to coding standards, best practices, SOLID principles, and design patterns. Identifies code smells, maintainability issues, and suggests refactoring opportunities. Produces code quality analysis reports with specific findings and recommendations.

Spring Boot Specialist: Analyzes Spring Boot-specific implementations including dependency injection patterns, configuration management, annotation usage, and Spring Boot conventions. Reviews actuator setup and monitoring configuration. Produces Spring Boot-specific review reports covering framework usage, configuration patterns, and best practices.

Orchestrator: Ensures all personas complete their work successfully. Tracks completion status and deadlines. Creates a short summary report that compiles the main information from each artifact generated. Generates a project status dashboard showing overall orchestration progress. Coordinates communication between personas. Generates all artifacts in the artifacts/orchestration-analysis-report/ folder.

Analyst: Analyzes all artifacts and creates a comprehensive report that identifies contradictions between artifacts. Identifies trends and insights across all generated artifacts. Performs gap analysis to identify missing elements or unaddressed requirements. Creates quality metrics and completeness scoring for all artifacts. Generates risk assessment reports with mitigation strategies. Produces prioritized recommendations with implementation roadmaps. Generates all artifacts in the artifacts/orchestration-analysis-report/ folder.

## Sequence

1. Code Quality Reviewer analyzes Java codebase for quality and best practices - Reviews Java code files for adherence to coding standards, SOLID principles, design patterns, and code maintainability. Identifies code smells, anti-patterns, and refactoring opportunities. Produces code-quality-review.md artifact.

2. Spring Boot Specialist reviews Spring Boot implementation and configuration - Analyzes Spring Boot-specific code including dependency injection, configuration files, annotations, and framework conventions. Reviews actuator endpoints and monitoring setup. Produces spring-boot-review.md artifact.

3. Orchestrator compiles summary report and status dashboard - Reviews all artifacts from Code Quality Reviewer and Spring Boot Specialist. Creates executive summary compiling main findings from each review. Generates project status dashboard showing overall orchestration progress and completion status. Produces artifacts/orchestration-analysis-report/project-summary.md and artifacts/orchestration-analysis-report/status-dashboard.md artifacts.

4. Analyst performs comprehensive analysis and generates final reports - Analyzes all artifacts for contradictions, trends, and insights. Performs gap analysis to identify missing review areas. Creates quality metrics and completeness scoring. Generates risk assessment with mitigation strategies. Produces prioritized recommendations with implementation roadmaps. Produces artifacts/orchestration-analysis-report/gap-analysis.md, artifacts/orchestration-analysis-report/quality-metrics.md, artifacts/orchestration-analysis-report/risk-assessment.md, and artifacts/orchestration-analysis-report/prioritized-recommendations.md artifacts.

