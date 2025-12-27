# Multi-Persona Orchestrator

A structured system for generating and executing multi-persona AI orchestrations. This tool helps you create comprehensive, step-by-step orchestrations that leverage multiple AI personas working together to accomplish complex tasks.

## What It Does

The Multi-Persona Orchestrator transforms a high-level idea into a complete, executable orchestration system. It creates:

- **Structured orchestration definitions** with clear personas, sequences, and dependencies
- **Persona prompt files** (CRISPE format) that can be executed step-by-step with AI assistants
- **Execution guides** for running the complete orchestration
- **Organized artifact storage** for all outputs generated during orchestration execution

## Problem It Solves

When working with AI assistants on complex, multi-step projects, you often need:

- **Multiple perspectives**: Different personas with specialized expertise (architect, writer, analyst, etc.)
- **Clear dependencies**: Steps that build upon previous work in the correct order
- **Organized outputs**: All artifacts stored in a structured, easy-to-navigate format
- **Quality assurance**: Built-in Orchestrator and Analyst personas to track progress and identify issues
- **Reusability**: Orchestration templates that can be executed multiple times with different inputs

This generator automates the creation of all these components, ensuring consistency and completeness.

## Quick Start

### Generate Your First Orchestration in 5 Minutes

1. **Open `orchestration-guide.md`** with your AI assistant (Cursor, ChatGPT, Claude, etc.)

2. **Describe your orchestration idea**:
   ```
   "I want to create an orchestration for [your goal here]"
   ```
   Example: "I want to create an orchestration for generating API documentation"

3. **Follow the 6-step process** in `orchestration-guide.md`:
   - Step 1: Provide your orchestration requirements
   - Step 2: Review and approve the generated orchestration definition
   - Step 3: Directory structure is created automatically
   - Step 4: Persona files are generated
   - Step 5: Execution guide is created
   - Step 6: Documentation is generated

4. **Execute your orchestration**:
   - Ask your AI assistant to execute the instructions in `orchestrations/<your-orchestration-name>/orchestration-guide.md`
   - The LLM will execute all personas sequentially and generate artifacts
   - Review artifacts in `orchestrations/<your-orchestration-name>/artifacts/`

5. **Review results**:
   - Check `artifacts/orchestration-analysis-report/` for summary and quality metrics
   - Use the analysis reports to identify any gaps or improvements

### Example Orchestrations

**Demo Orchestration**: See `docs/demo-orchestration/java-and-spring-boot-code-review/` for a complete, working demo orchestration that demonstrates:
- Complete orchestration structure with all components
- All personas fully implemented in CRISPE format
- Artifact generation and management
- Quality assurance and analysis
- Code review use case (Java and Spring Boot code review)

**Note**: The demo orchestration in `docs/demo-orchestration/java-and-spring-boot-code-review/` is a complete, working example ideal for learning the system. It shows how multiple personas work together to perform comprehensive code reviews with quality assurance and analysis.

### Need Help?

- **Troubleshooting**: See `docs/troubleshooting.md` for common issues and solutions
- **Detailed Guide**: Follow `orchestration-guide.md` for step-by-step instructions
- **Templates**: Reference `templates/` for orchestration and persona formats

## How It Works

The generator follows a 6-step process (defined in `orchestration-guide.md`):

1. **Initial Requirements Collection**: Gathers your orchestration idea and proposes personas
2. **Orchestration Definition Generation**: Creates a structured orchestration definition with personas, sequence, and dependencies
3. **Directory Structure Creation**: Organizes everything into a dedicated orchestration folder
4. **Persona Specification Generation**: Creates individual CRISPE-formatted persona prompt files
5. **Execution Guide Creation**: Generates instructions for running the complete orchestration
6. **Documentation Generation**: Creates README and project documentation

## Project Structure

```
prompt-orchestration-generator/
├── orchestration-guide.md               # Main orchestrator - follow this to generate orchestrations
├── templates/
│   ├── orchestration-definition-template.md  # Template for creating orchestration definitions
│   └── persona-template.md              # Template for generating persona prompts
├── docs/                         # Project documentation
└── orchestrations/                      # Generated orchestrations (one folder per orchestration)
    └── <orchestration-name>/
        ├── personas/             # Individual persona prompt files
        │   ├── 01-persona-name.md
        │   ├── 02-persona-name.md
        │   └── ...
        ├── artifacts/            # All orchestration outputs
        │   ├── requirements.md
        │   ├── orchestration-definition.md
        │   ├── orchestration-analysis-report/  # Orchestrator and Analyst reports
        │   └── ...              # Additional artifacts from personas
        ├── orchestration-guide.md    # Instructions for LLM to execute the orchestration
        └── README.md            # Orchestration-specific documentation
```

## Key Features

### Multi-Persona Orchestrations
Each orchestration uses multiple specialized personas (e.g., Senior Architect, Technical Writer, Domain Expert) that work together to accomplish the goal.

### Built-in Quality Assurance
Every orchestration includes two default personas:
- **Orchestrator**: Tracks completion, creates summary reports, and coordinates between personas
- **Analyst**: Performs gap analysis, identifies contradictions, and generates quality metrics

### CRISPE Format
All persona prompts follow the CRISPE framework (Context, Role, Instructions, Style, Parameters, Examples) for maximum clarity and effectiveness.

### Artifact Management
- All outputs are stored in organized `artifacts/` folders
- Clear dependency tracking between steps
- Consistent naming conventions (kebab-case)
- Special subfolder for analysis reports

### Validation & Quality Checks
- Comprehensive validation rules ensure orchestration completeness
- Consistency checks verify persona names match across sections
- Dependency validation prevents circular references
- Quality assurance checklist before orchestration finalization

## Usage

### Generating a New Orchestration

1. **Start the process**: Follow the steps in `orchestration-guide.md` with your AI assistant
2. **Describe your orchestration**: Provide a high-level description of what you want to accomplish
3. **Review personas**: The system will propose personas - you can add or modify them
4. **Execute the orchestration**: Ask your AI assistant to execute the instructions in `orchestration-execution-guide.md`
5. **Review outputs**: All artifacts are generated in the `artifacts/` folder

### Example Orchestration Types

- **Architecture Reviews**: Analyze and document system architecture with multiple expert perspectives
- **Documentation Generation**: Create comprehensive documentation with writers, reviewers, and editors
- **Requirements Analysis**: Gather and analyze requirements with domain experts and analysts
- **Code Reviews**: Multi-perspective code analysis with architects, security experts, and testers
- **Project Planning**: Create detailed project plans with planners, estimators, and risk analysts

## Requirements

- An AI assistant (like Cursor, ChatGPT, Claude, etc.) that can follow structured prompts
- Basic familiarity with markdown files
- Ability to execute multi-step processes

## Configuration

The project includes configuration files for optimal AI assistant experience:

- **`.cursorrules`**: Coding preferences and AI assistant instructions
- **`.vscode/settings.json`**: Workspace-specific editor settings
- **`.gitignore`**: Excludes system files and temporary files from version control

## Documentation

- **`orchestration-guide.md`**: Step-by-step guide for generating orchestrations
- **`templates/`**: Templates for orchestration definitions and persona creation
- **`docs/`**: Additional project documentation and references
  - **`docs/troubleshooting.md`**: Common issues and solutions
- **`quality-assurance/`**: Quality assurance and validation resources
  - **`quality-assurance/validation-guide.md`**: Instructions for validating orchestrations and personas
  - **`docs/project-structure-reference.md`**: Directory structure documentation
  - **`docs/documentation-style-guide.md`**: Formatting standards for documentation

## Best Practices

1. **Be specific**: The more detail you provide in the initial requirements, the better the generated orchestration
2. **Review personas**: Ensure the proposed personas match your needs before proceeding
3. **Execute the orchestration**: Ask your LLM to execute `orchestration-execution-guide.md` which handles all personas automatically
4. **Check artifacts**: Review generated artifacts after execution completes
5. **Use analysis reports**: Leverage Orchestrator and Analyst outputs to ensure quality

## Contributing

When adding new orchestrations or improving templates:

- Follow the structure defined in `orchestration-guide.md`
- Maintain consistency with existing templates
- Update documentation as needed
- Ensure all validation rules pass

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Note**: This is a orchestration generation system. The actual execution of orchestrations requires an AI assistant that can follow the generated persona prompts.

