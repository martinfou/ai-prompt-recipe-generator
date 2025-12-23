# Prompt Recipe Generator

A structured system for generating and executing multi-persona AI recipes. This tool helps you create comprehensive, step-by-step recipes that leverage multiple AI personas working together to accomplish complex tasks.

## What It Does

The Prompt Recipe Generator transforms a high-level idea into a complete, executable recipe system. It creates:

- **Structured recipe definitions** with clear personas, sequences, and dependencies
- **Persona prompt files** (CRISPE format) that can be executed step-by-step with AI assistants
- **Execution guides** for running the complete recipe
- **Organized artifact storage** for all outputs generated during recipe execution

## Problem It Solves

When working with AI assistants on complex, multi-step projects, you often need:

- **Multiple perspectives**: Different personas with specialized expertise (architect, writer, analyst, etc.)
- **Clear dependencies**: Steps that build upon previous work in the correct order
- **Organized outputs**: All artifacts stored in a structured, easy-to-navigate format
- **Quality assurance**: Built-in Recipe Manager and Recipe Analyst personas to track progress and identify issues
- **Reusability**: Recipe templates that can be executed multiple times with different inputs

This generator automates the creation of all these components, ensuring consistency and completeness.

## Quick Start

### Generate Your First Recipe in 5 Minutes

1. **Open `recipe-guide.md`** with your AI assistant (Cursor, ChatGPT, Claude, etc.)

2. **Describe your recipe idea**:
   ```
   "I want to create a recipe for [your goal here]"
   ```
   Example: "I want to create a recipe for generating API documentation"

3. **Follow the 6-step process** in `recipe-guide.md`:
   - Step 1: Provide your recipe requirements
   - Step 2: Review and approve the generated recipe definition
   - Step 3: Directory structure is created automatically
   - Step 4: Persona files are generated
   - Step 5: Execution guide is created
   - Step 6: Documentation is generated

4. **Execute your recipe**:
   - Ask your AI assistant to execute the instructions in `recipes/<your-recipe-name>/recipe-execution-guide.md`
   - The LLM will execute all personas sequentially and generate artifacts
   - Review artifacts in `recipes/<your-recipe-name>/artifacts/`

5. **Review results**:
   - Check `artifacts/recipe-analysis-report/` for summary and quality metrics
   - Use the analysis reports to identify any gaps or improvements

### Example Recipes

**Demo Recipe**: See `docs/demo-recipe/java-and-spring-boot-code-review/` for a complete, working demo recipe that demonstrates:
- Complete recipe structure with all components
- All personas fully implemented in CRISPE format
- Artifact generation and management
- Quality assurance and analysis
- Code review use case (Java and Spring Boot code review)

**Note**: The demo recipe in `docs/demo-recipe/java-and-spring-boot-code-review/` is a complete, working example ideal for learning the system. It shows how multiple personas work together to perform comprehensive code reviews with quality assurance and analysis.

### Need Help?

- **Troubleshooting**: See `docs/troubleshooting.md` for common issues and solutions
- **Detailed Guide**: Follow `recipe-guide.md` for step-by-step instructions
- **Templates**: Reference `templates/` for recipe and persona formats

## How It Works

The generator follows a 6-step process (defined in `recipe-guide.md`):

1. **Initial Requirements Collection**: Gathers your recipe idea and proposes personas
2. **Recipe Definition Generation**: Creates a structured recipe definition with personas, sequence, and dependencies
3. **Directory Structure Creation**: Organizes everything into a dedicated recipe folder
4. **Persona Specification Generation**: Creates individual CRISPE-formatted persona prompt files
5. **Execution Guide Creation**: Generates instructions for running the complete recipe
6. **Documentation Generation**: Creates README and project documentation

## Project Structure

```
prompt-recipe-generator/
├── recipe-guide.md               # Main orchestrator - follow this to generate recipes
├── templates/
│   ├── recipe-definition-template.md  # Template for creating recipe definitions
│   └── persona-template.md              # Template for generating persona prompts
├── docs/                         # Project documentation
└── recipes/                      # Generated recipes (one folder per recipe)
    └── <recipe-name>/
        ├── personas/             # Individual persona prompt files
        │   ├── 01-persona-name.md
        │   ├── 02-persona-name.md
        │   └── ...
        ├── artifacts/            # All recipe outputs
        │   ├── recipe-requirements.md
        │   ├── recipe-definition.md
        │   ├── recipe-analysis-report/  # RM and Analyst reports
        │   └── ...              # Additional artifacts from personas
        ├── recipe-execution-guide.md    # Instructions for LLM to execute the recipe
        └── README.md            # Recipe-specific documentation
```

## Key Features

### Multi-Persona Recipes
Each recipe uses multiple specialized personas (e.g., Senior Architect, Technical Writer, Domain Expert) that work together to accomplish the goal.

### Built-in Quality Assurance
Every recipe includes two default personas:
- **Recipe Manager**: Tracks completion, creates summary reports, and coordinates between personas
- **Recipe Analyst**: Performs gap analysis, identifies contradictions, and generates quality metrics

### CRISPE Format
All persona prompts follow the CRISPE framework (Context, Role, Instructions, Style, Parameters, Examples) for maximum clarity and effectiveness.

### Artifact Management
- All outputs are stored in organized `artifacts/` folders
- Clear dependency tracking between steps
- Consistent naming conventions (kebab-case)
- Special subfolder for analysis reports

### Validation & Quality Checks
- Comprehensive validation rules ensure recipe completeness
- Consistency checks verify persona names match across sections
- Dependency validation prevents circular references
- Quality assurance checklist before recipe finalization

## Usage

### Generating a New Recipe

1. **Start the process**: Follow the steps in `recipe-guide.md` with your AI assistant
2. **Describe your recipe**: Provide a high-level description of what you want to accomplish
3. **Review personas**: The system will propose personas - you can add or modify them
4. **Execute the recipe**: Ask your AI assistant to execute the instructions in `recipe-execution-guide.md`
5. **Review outputs**: All artifacts are generated in the `artifacts/` folder

### Example Recipe Types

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

- **`recipe-guide.md`**: Step-by-step guide for generating recipes
- **`templates/`**: Templates for recipe definitions and persona creation
- **`docs/`**: Additional project documentation and references
  - **`docs/troubleshooting.md`**: Common issues and solutions
- **`quality-assurance/`**: Quality assurance and validation resources
  - **`quality-assurance/validation-guide.md`**: Instructions for validating recipes and personas
  - **`docs/project-structure-reference.md`**: Directory structure documentation
  - **`docs/documentation-style-guide.md`**: Formatting standards for documentation

## Best Practices

1. **Be specific**: The more detail you provide in the initial requirements, the better the generated recipe
2. **Review personas**: Ensure the proposed personas match your needs before proceeding
3. **Execute the recipe**: Ask your LLM to execute `recipe-execution-guide.md` which handles all personas automatically
4. **Check artifacts**: Review generated artifacts after execution completes
5. **Use analysis reports**: Leverage Recipe Manager and Recipe Analyst outputs to ensure quality

## Contributing

When adding new recipes or improving templates:

- Follow the structure defined in `recipe-guide.md`
- Maintain consistency with existing templates
- Update documentation as needed
- Ensure all validation rules pass

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Note**: This is a recipe generation system. The actual execution of recipes requires an AI assistant that can follow the generated persona prompts.

