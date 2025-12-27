# Project Flow Diagram

This document provides visual flow diagrams for understanding the Multi-Persona Orchestrator system architecture and processes.

## Orchestration Generation Flow

This diagram shows the complete process for generating a new orchestration from initial requirements to final documentation.

```mermaid
flowchart TD
    Start([User Provides<br/>Orchestration Idea]) --> Step1[Step 1: Initial Requirements Collection]
    
    Step1 --> Step1_1[1.1: Collect Orchestration Type<br/>Save to requirements.md]
    Step1_1 --> Step1_2[1.2: Propose 10 Personas<br/>Include Orchestrator & Analyst<br/>Append to requirements.md]
    Step1_2 --> Step2[Step 2: Generate Orchestration Definition]
    
    Step2 --> Step2_Read[Read Templates<br/>orchestration-definition-template.md]
    Step2_Read --> Step2_Gen[Generate orchestration-definition.md<br/>Answer template questions]
    Step2_Gen --> Step2_5[Step 2.5: Validate Definition<br/>Check completeness, consistency, logic]
    
    Step2_5 --> Step2_5_Fix{Fix Errors?}
    Step2_5_Fix -->|Yes| Step2_Gen
    Step2_5_Fix -->|No| Step2_6[Step 2.6: Define Artifact Organization<br/>Generate 3 options, user selects]
    
    Step2_6 --> Step2_6_Gen[Generate organization-schema.md<br/>Document selected structure]
    Step2_6_Gen --> Step3[Step 3: Create Directory Structure]
    
    Step3 --> Step3_1[Extract Orchestration Name<br/>Create orchestrations/name/]
    Step3_1 --> Step3_2[Create artifacts/ subdirectory<br/>Create org subdirs if needed]
    Step3_2 --> Step3_3[Move requirements.md<br/>Move orchestration-definition.md<br/>Move organization-schema.md<br/>to artifacts/]
    Step3_3 --> Step3_4[Verify Root Cleanup<br/>Delete any root copies]
    Step3_4 --> Step4[Step 4: Generate Persona Files]
    
    Step4 --> Step4_Read[Read persona-template.md<br/>Read orchestration-definition.md<br/>Read organization-schema.md]
    Step4_Read --> Step4_Gen[Generate Persona Files<br/>Create personas/ directory<br/>Generate NN-persona-name.md files<br/>Include Compiler persona]
    Step4_Gen --> Step4_5{Step 4.5:<br/>Validate?}
    
    Step4_5 -->|Yes| Step4_5_Val[Validate Persona Files<br/>Check structure, CRISPE sections, paths]
    Step4_5_Val --> Step4_5_Fix{Fix Errors?}
    Step4_5_Fix -->|Yes| Step4_Gen
    Step4_5_Fix -->|No| Step5
    Step4_5 -->|No| Step5[Step 5: Generate Execution Guide]
    
    Step5 --> Step5_Gen[Create orchestration-guide.md<br/>Write LLM execution instructions]
    Step5_Gen --> Step6[Step 6: Generate Documentation]
    
    Step6 --> Step6_Gen[Create README.md<br/>Document usage and structure]
    Step6_Gen --> Step6_Verify[Final Root Cleanup Verification]
    Step6_Verify --> End([Orchestration Ready<br/>for Execution])
    
    style Start fill:#e1f5ff
    style End fill:#c8e6c9
    style Step2_5 fill:#ffccbc
    style Step2_6 fill:#e1bee7
    style Step4_5 fill:#fff9c4
    style Step3_3 fill:#ffccbc
    style Step3_4 fill:#ffccbc
    style Step6_Verify fill:#ffccbc
```

## Orchestration Execution Flow

This diagram shows how an orchestration is executed by an LLM following the generated execution guide.

```mermaid
flowchart TD
    Start([User Requests<br/>Orchestration Execution]) --> ReadGuide[LLM Reads<br/>orchestration-guide.md]
    
    ReadGuide --> ReadDef[Read orchestration-definition.md<br/>Understand sequence]
    ReadDef --> Init[Initialize Execution<br/>Create artifacts/ directory<br/>Create orchestration-analysis-report/]
    
    Init --> Loop{More Steps<br/>in Sequence?}
    
    Loop -->|Yes| Step[Execute Next Persona]
    Step --> ReadPersona[Read Persona File<br/>NN-persona-name.md]
    ReadPersona --> ReadInputs[Read Required Input Artifacts<br/>from artifacts/]
    ReadInputs --> Execute[Execute Persona Instructions<br/>Follow CRISPE format]
    
    Execute --> CheckType{Persona Type?}
    CheckType -->|Orchestrator/Analyst| WriteAnalysis[Write Artifacts to<br/>artifacts/orchestration-analysis-report/]
    CheckType -->|Compiler| WriteFinal[Write Artifacts to<br/>artifacts/final-product/]
    CheckType -->|Standard Persona| WriteStandard[Write Artifacts to<br/>artifacts/ or org schema paths]
    
    WriteAnalysis --> Verify[Verify Artifacts Created<br/>Check Definition of Done]
    WriteFinal --> Verify
    WriteStandard --> Verify
    
    Verify --> Track[Update Progress Tracking]
    Track --> Loop
    
    Loop -->|No| FinalCheck[Final Validation<br/>All artifacts generated]
    FinalCheck --> Complete([Orchestration Complete<br/>All Artifacts Available])
    
    style Start fill:#e1f5ff
    style Complete fill:#c8e6c9
    style CheckType fill:#fff9c4
    style WriteAnalysis fill:#e1bee7
    style WriteFinal fill:#c5e1a5
    style WriteStandard fill:#b3e5fc
```

## System Architecture Overview

This diagram shows the overall system structure and component relationships.

```mermaid
graph TB
    subgraph "Root Directory"
        OG[orchestration-guide.md<br/>Main Orchestrator]
        Templates[templates/<br/>Templates Directory]
        Docs[docs/<br/>Documentation]
        Orchestrations[orchestrations/<br/>Generated Orchestrations]
    end
    
    subgraph "Templates"
        ODT[orchestration-definition-template.md]
        PT[persona-template.md]
    end
    
    subgraph "Documentation"
        Flow[project-flow-diagram.md]
        Troubleshooting[troubleshooting.md]
        StyleGuide[documentation-style-guide.md]
        ProjectRef[project-structure-reference.md]
        Demo[demo-orchestration/<br/>Complete Example]
    end
    
    subgraph "Generated Orchestration"
        OG2[orchestration-guide.md<br/>Execution Instructions]
        README[README.md<br/>User Documentation]
        Personas[personas/<br/>Persona Files]
        Artifacts[artifacts/<br/>Generated Outputs]
    end
    
    subgraph "Personas Directory"
        P1[01-persona-name.md]
        P2[02-persona-name.md]
        P3[03-orchestrator.md]
        P4[04-analyst.md]
    end
    
    subgraph "Artifacts Directory"
        Req[requirements.md]
        Def[orchestration-definition.md]
        OrgSchema[organization-schema.md]
        Output1[artifact-1.md]
        Output2[artifact-2.md]
        Analysis[orchestration-analysis-report/<br/>Analysis Reports]
        FinalProduct[final-product/<br/>Final Compiled Product]
    end
    
    subgraph "Analysis Reports"
        Summary[project-summary.md]
        Dashboard[status-dashboard.md]
        Gap[gap-analysis.md]
        Metrics[quality-metrics.md]
        Risk[risk-assessment.md]
        Recommendations[prioritized-recommendations.md]
    end
    
    OG --> Templates
    OG --> Orchestrations
    Templates --> ODT
    Templates --> PT
    Docs --> Flow
    Docs --> Troubleshooting
    Docs --> Demo
    
    Orchestrations --> OG2
    Orchestrations --> README
    Orchestrations --> Personas
    Orchestrations --> Artifacts
    
    Personas --> P1
    Personas --> P2
    Personas --> P3
    Personas --> P4
    Personas --> P5
    
    Artifacts --> Req
    Artifacts --> Def
    Artifacts --> OrgSchema
    Artifacts --> Output1
    Artifacts --> Output2
    Artifacts --> Analysis
    Artifacts --> FinalProduct
    
    Analysis --> Summary
    Analysis --> Dashboard
    Analysis --> Gap
    Analysis --> Metrics
    Analysis --> Risk
    Analysis --> Recommendations
    
    ODT -.->|Used in Step 2| Def
    PT -.->|Used in Step 4| P1
    PT -.->|Used in Step 4| P2
    PT -.->|Used in Step 4| P3
    PT -.->|Used in Step 4| P4
    PT -.->|Used in Step 4| P5
    
    style OG fill:#4caf50
    style Templates fill:#2196f3
    style Docs fill:#ff9800
    style Orchestrations fill:#9c27b0
    style Analysis fill:#f44336
```

## Persona Execution Sequence

This diagram shows the typical execution sequence of personas in an orchestration.

```mermaid
sequenceDiagram
    participant User
    participant LLM
    participant Guide as orchestration-guide.md
    participant Def as orchestration-definition.md
    participant P1 as Persona 1
    participant P2 as Persona 2
    participant P3 as Orchestrator
    participant P4 as Analyst
    participant Artifacts as artifacts/
    
    User->>LLM: Execute orchestration
    LLM->>Guide: Read execution guide
    LLM->>Def: Read orchestration definition
    
    Note over LLM,Artifacts: Execute Personas in Sequence
    
    LLM->>P1: Execute Persona 1
    P1->>Artifacts: Read requirements.md
    P1->>Artifacts: Write artifact-1.md
    
    LLM->>P2: Execute Persona 2
    P2->>Artifacts: Read artifact-1.md
    P2->>Artifacts: Write artifact-2.md
    
    Note over LLM,Artifacts: Coordination & Analysis Phase
    
    LLM->>P3: Execute Orchestrator
    P3->>Artifacts: Read all artifacts
    P3->>Artifacts: Write orchestration-analysis-report/<br/>project-summary.md
    P3->>Artifacts: Write orchestration-analysis-report/<br/>status-dashboard.md
    
    LLM->>P4: Execute Analyst
    P4->>Artifacts: Read all artifacts
    P4->>Artifacts: Write orchestration-analysis-report/<br/>gap-analysis.md
    P4->>Artifacts: Write orchestration-analysis-report/<br/>quality-metrics.md
    P4->>Artifacts: Write orchestration-analysis-report/<br/>risk-assessment.md
    P4->>Artifacts: Write orchestration-analysis-report/<br/>prioritized-recommendations.md
    
    LLM->>P5: Execute Compiler
    P5->>Artifacts: Read all artifacts
    P5->>Artifacts: Read organization-schema.md
    P5->>Artifacts: Write final-product/<br/>complete-report.md
    P5->>Artifacts: Write final-product/<br/>executive-summary.md
    P5->>Artifacts: Write final-product/<br/>README.md
    
    LLM->>User: Orchestration Complete
    User->>Artifacts: Review generated artifacts
    User->>Artifacts: Review final-product/
```

## File Lifecycle and Movement

This diagram shows how files move through the system during orchestration generation.

```mermaid
stateDiagram-v2
    [*] --> RootTemp: Step 1-2: Create Files
    
    state RootTemp {
        requirements.md
        orchestration-definition.md
    }
    
    RootTemp --> OrchestrationDir: Step 3: Move Files
    
    state OrchestrationDir {
        state artifacts {
            requirements.md
            orchestration-definition.md
        }
        state personas {
            [*] --> Generated: Step 4: Generate
            Generated: 01-persona.md
            Generated: 02-persona.md
            Generated: 03-orchestrator.md
            Generated: 04-analyst.md
        }
        state execution {
            [*] --> Created: Step 5: Create
            Created: orchestration-guide.md
        }
        state docs {
            [*] --> Written: Step 6: Write
            Written: README.md
        }
    }
    
    OrchestrationDir --> Execution: Step 5-6: Generate Guides
    
    state Execution {
        state artifacts_exec {
            [*] --> Generated: During Execution
            Generated: artifact-1.md
            Generated: artifact-2.md
            state analysis {
                [*] --> Reports: Orchestrator/Analyst
                Reports: project-summary.md
                Reports: status-dashboard.md
                Reports: gap-analysis.md
                Reports: quality-metrics.md
                Reports: risk-assessment.md
                Reports: prioritized-recommendations.md
            }
        }
    }
    
    Execution --> [*]: Complete
    
    note right of RootTemp
        Files created temporarily
        at root level
    end note
    
    note right of OrchestrationDir
        Files moved to
        orchestration directory
        Root must be clean
    end note
```

## Validation Points

This diagram shows where validation occurs in the generation process.

```mermaid
flowchart LR
    Step2[Step 2:<br/>Generate Definition] --> V1[Validation 2.5<br/>Mandatory]
    V1 -->|Pass| Step3[Step 3:<br/>Create Structure]
    V1 -->|Fail| Fix1[Fix Errors]
    Fix1 --> Step2
    
    Step4[Step 4:<br/>Generate Personas] --> V2{Validation 4.5<br/>Optional}
    V2 -->|Pass| Step5[Step 5:<br/>Generate Guide]
    V2 -->|Fail| Fix2[Fix Errors]
    Fix2 --> Step4
    
    Step3 --> Cleanup1[Verify Root Cleanup]
    Step5 --> Cleanup2[Final Root Cleanup]
    
    style V1 fill:#ffccbc
    style V2 fill:#fff9c4
    style Cleanup1 fill:#ffccbc
    style Cleanup2 fill:#ffccbc
```

## Key Concepts

### Orchestration Generation
- **7-Step Process**: Requirements → Definition → Validation → Organization → Structure → Personas → Guide → Documentation
- **Artifact Organization**: Step 2.6 allows users to customize how artifacts are organized (3 options or custom)
- **Validation Points**: Mandatory validation at Step 2.5, optional but recommended at Step 4.5
- **Compiler Persona**: Final persona that compiles all artifacts into unified final product
- **File Cleanup**: Critical requirement to keep root directory clean after Step 3

### Orchestration Execution
- **Sequential Execution**: Personas execute in order defined by sequence
- **Artifact Dependencies**: Later personas read artifacts from earlier personas
- **Special Folders**: Orchestrator and Analyst write to `orchestration-analysis-report/` subfolder

### System Components
- **Templates**: Reusable templates for definitions and personas
- **Generated Orchestrations**: Each orchestration is self-contained in `orchestrations/` directory
- **Documentation**: Comprehensive guides and references in `docs/` directory

---

**Note**: These diagrams use Mermaid.js syntax and can be rendered in Markdown viewers that support Mermaid (e.g., GitHub, GitLab, many documentation tools).

