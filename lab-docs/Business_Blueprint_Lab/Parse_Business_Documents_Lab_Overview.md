# Business Document to BPMN Process - Lab Overview

## Introduction

This hands-on lab teaches you how to transform business documentation into executable IBM Business Automation Workflow (BAW) processes using Bob's specialized modes and config-driven BPMN generation. You'll experience the complete workflow from document analysis to deployed process - using AI-assisted tools that bridge the gap between business requirements and technical implementation.

This lab demonstrates a **real-world case management scenario** from Services Australia, showing how complex business processes with multiple actors, parallel flows, and decision gateways can be rapidly modeled and deployed.

## What You'll Build

A complete BAW solution including:

### Business Objects (Data Model)
- **CarerPaymentApplication** - Main application entity
- **CareReceiver** - Person receiving care details
- **MedicalEvidence** - Clinical assessment data
- **FinancialAssessment** - Income and asset evaluation
- **DecisionOutcome** - Final determination record

### BPMN Process (Workflow)
- **10 major process steps** from application receipt to case closure
- **5 swim lanes** for different actors (Customer, Service Officer, Social Worker, Medical Team, Delegate)
- **Parallel execution** (medical evidence + financial assessment running concurrently)
- **Decision gateways** (eligibility check, evidence sufficiency, approval decision)
- **Timer events** (21-day evidence deadline, 14-day reminder)
- **Milestones** (Application Intake, Assessment, Decision, Notification)
- **Exception handling** (missing evidence, disputes, urgent cases)

### Supporting Artifacts
- **Discovery report** documenting business entities and assumptions
- **Business object catalog** organized by Services Australia context
- **BPMN configuration file** (JSON) with pre-defined element IDs
- **Mermaid diagram** for process visualization
- **Dual BPMN files** (IBM BAW + Standard BPMN 2.0)

## Lab Details

- **Duration**: 90 minutes
- **Difficulty**: Intermediate to Advanced
- **Format**: AI-assisted, hands-on development
- **Tools**: Bob AI Assistant with BAW Blueprint Parser mode + BPMN_tools Python scripts
- **Domain**: Government Services - Case Management

## Prerequisites

Before starting this lab, you should have:

- IBM Business Automation Workflow v18.0+ installed
- Access to IBM BAW Process Designer
- Bob AI Assistant configured with BAW modes
- Python 3.8+ installed
- Git installed on your machine
- VS Code with Bob extension
- Modern web browser (Chrome 85+, Firefox 90+, Safari 14+, or Edge 85+)
- Basic knowledge of:
  - Business process modeling concepts
  - BPMN notation (helpful but not required)
  - JSON file format
  - BAW Process Designer (helpful but not required)

## Learning Objectives

By completing this lab, you will learn to:

1. **Use Bob's BAW Blueprint Parser Mode** to analyze business documents
2. **Extract business objects** from unstructured business documentation
3. **Generate BPMN configuration files** with proper structure and element IDs
4. **Understand config-driven BPMN generation** approach
5. **Use Python tools** to generate BPMN XML from JSON configs
6. **Work with complex process patterns** (parallel flows, decision gateways, swim lanes)
7. **Model case management workflows** with multiple actors and milestones
8. **Generate dual BPMN outputs** (IBM BAW + Standard BPMN 2.0)
9. **Package and deploy** complete solutions to BAW servers
10. **Document business assumptions** and traceability

## Bob's BAW Development Modes

This lab introduces specialized Bob modes and tools for business process development:

### 📘 BAW Blueprint Parser Mode

**Purpose**: Transform business documentation into structured BAW artifacts

**Capabilities**:
- Parse business blueprint documents (PDFs, Word docs, Markdown)
- Extract business entities, fields, relationships, and enumerations
- Generate JSON business object definitions
- Discover business processes and workflows
- Generate BPMN configuration files (JSON)
- Create Mermaid diagrams for visualization
- Document assumptions and traceability
- Organize artifacts by business context (catalogs)
- Register business objects with deterministic class IDs

**Key Features**:
- Understands business language and concepts
- Normalizes data models to repository conventions
- Identifies process actors, activities, and decision points
- Pre-defines all BPMN element IDs for deterministic generation
- Links processes to business objects (data flow)
- Creates comprehensive discovery reports

**Reference**: See `docs/BAW_BLUEPRINT_PARSER_MODE.md` for detailed workflow

### 🔧 BPMN_tools (Python Scripts)

**Purpose**: Generate BPMN 2.0 XML from JSON configuration files

**Capabilities**:
- Load and validate JSON configuration files
- Generate IBM BAW-compatible BPMN XML
- Generate standard BPMN 2.0 XML (for generic viewers)
- Support all BPMN elements (tasks, gateways, events, lanes, milestones)
- Validate BPMN structure and connectivity
- Provide detailed generation reports

**Key Features**:
- Config-driven approach (declarative, not imperative)
- Dual output generation (IBM BAW + Standard BPMN 2.0)
- Deterministic generation from same config
- Validation before generation
- Support for IBM BPM extensions (milestones)

**Reference**: See `BPMN_tools/README.md` and `BPMN_tools/CONFIG_SCHEMA_DESIGN.md`

### 📦 BAW Package Manager Mode

**Purpose**: Package and deploy BAW artifacts to BAW servers

**Capabilities**:
- Scan and discover business objects and processes
- Generate TWX toolkit packages
- Register business objects with unique class IDs
- Deploy toolkits to BAW servers
- Monitor deployment status
- Manage toolkit versions

**Reference**: See `docs/BAW_PACKAGE_MANAGER_MODE.md`

## Lab Structure

The lab is divided into six main parts:

### Part 1: Lab Setup (10 minutes)
- Verify Bob configuration and Python environment
- Review repository structure
- Place business blueprint document
- Understand the case management scenario

### Part 2: Parse Business Document with Bob (25 minutes)
- Switch to BAW Blueprint Parser mode
- Request document parsing
- Review generated business objects (5 entities)
- Examine discovery report
- Understand catalog organization
- Review class ID registration

### Part 3: Generate BPMN Configuration (20 minutes)
- Request BPMN process generation from Bob
- Review generated JSON config file
- Understand config structure (roles, elements, flows, lanes, milestones)
- Examine Mermaid diagram visualization
- Validate config completeness

### Part 4: Generate BPMN XML (15 minutes)
- Use Python script to generate BPMN from config
- Review generated BPMN files (IBM BAW + Standard preview)
- Validate BPMN structure
- Understand dual-generation approach
- Open in BPMN viewer

### Part 5: Package and Deploy (15 minutes)
- Switch to BAW Package Manager mode
- Package business objects and BPMN process
- Deploy toolkit to BAW server
- Verify in Process Designer
- Test process instantiation

### Part 6: Review and Next Steps (5 minutes)
- Summary of artifacts created
- Best practices learned
- Advanced scenarios
- Additional resources

## What Makes This Lab Unique

### Real-World Complexity
- **Authentic government process** from Services Australia
- **10 detailed process steps** with realistic business rules
- **Multiple actors** with different responsibilities and delegation levels
- **Parallel execution** demonstrating concurrent task patterns
- **Decision gateways** with complex eligibility logic
- **Exception handling** for real-world scenarios

### Complete Workflow Coverage
- **Document → Business Objects** - AI-powered extraction
- **Document → BPMN Config** - Process discovery and modeling
- **Config → BPMN XML** - Deterministic generation
- **Artifacts → Deployment** - Complete packaging and deployment

### Config-Driven Approach
- **Separation of concerns** - AI analyzes, Python generates
- **Deterministic output** - Same config always produces same BPMN
- **Version control friendly** - JSON configs are readable and diffable
- **Validation ready** - Config can be validated before generation
- **Reusable** - Same config can generate multiple formats

### Dual BPMN Generation
- **IBM BAW version** - Full-featured with IBM extensions (milestones)
- **Standard BPMN 2.0** - Generic viewer compatible (bpmn.io, Red Hat)
- **Consistent output** - Both generated from same config
- **Documentation friendly** - Standard version for sharing and documentation

## Case Management Scenario

### Services Australia - Carer Payment Application Review

**Business Context**: When a customer applies for Carer Payment (financial support for full-time carers), Services Australia must assess eligibility within 49 days.

**Process Complexity**:
- **5 actors**: Customer, Service Officer, Social Worker, Medical Assessment Team, Delegate
- **10 steps**: Application receipt → validation → assessment → evidence collection → decision → notification → closure
- **Parallel flows**: Medical evidence collection runs concurrently with financial assessment
- **Decision points**: Initial eligibility, evidence sufficiency, final approval
- **Conditional paths**: Social work assessment only for complex cases
- **Timer events**: 21-day evidence deadline, 14-day reminder
- **Business rules**: Income thresholds, care load requirements, SLA compliance

**Expected Outputs**:
- 5 business object JSON files
- 1 BPMN config JSON file
- 2 BPMN XML files (IBM BAW + Standard)
- 1 Mermaid diagram
- 1 discovery report
- 1 catalog file
- 1 TWX toolkit package

## Key Concepts Demonstrated

### Business Object Modeling
- **Entity extraction** from business documentation
- **Relationship mapping** between entities
- **Field normalization** with proper types and constraints
- **Enumeration identification** for controlled vocabularies
- **Nested object handling** for complex structures

### BPMN Process Modeling
- **Swim lanes** for actor separation
- **Milestones** for process phases
- **Parallel gateways** for concurrent execution
- **Exclusive gateways** for decision points
- **User tasks** for manual activities
- **Service tasks** for automated activities
- **Timer events** for deadline management
- **Message events** for notifications
- **Start/End events** for process boundaries

### Config-Driven Generation
- **Declarative configuration** (what, not how)
- **Pre-defined IDs** for all elements
- **Reference integrity** (flows link to elements, elements link to roles)
- **Validation rules** (connectivity, completeness, consistency)
- **Deterministic output** (same config → same BPMN)

## Success Criteria

You will have successfully completed this lab when you:

1. ✅ Parse the business blueprint document using Bob
2. ✅ Generate 5 business object JSON files
3. ✅ Generate BPMN configuration JSON with all required elements
4. ✅ Create BPMN XML files using Python tools
5. ✅ Understand the config-to-BPMN transformation
6. ✅ Package artifacts into TWX toolkit
7. ✅ Deploy toolkit to BAW server
8. ✅ View and validate process in BAW Process Designer
9. ✅ Understand the complete document-to-deployment workflow

## Expected Artifacts

After completing this lab, you will have created:

### Business Objects
```
business-objects/generated/
├── CarerPaymentApplication.json
├── CareReceiver.json
├── MedicalEvidence.json
├── FinancialAssessment.json
└── DecisionOutcome.json
```

### Process Artifacts
```
BPMN_tools/
├── configs/
│   └── carer_payment_review_process.json
├── output/
│   ├── carer_payment_review_process.bpmn (IBM BAW)
│   └── carer_payment_review_process-preview.bpmn (Standard)
└── diagrams/
    └── carer_payment_review_process.md (Mermaid)
```

### Documentation
```
business-objects/
├── catalogs/
│   └── services-australia-catalog.json
└── discovery/
    └── CarerPayment_discovery_report.md
```

### Deployment Package
```
output/
└── ServicesAustralia_CarerPayment_v1.0.twx
```

## Advanced Topics Covered

### Process Patterns
- **Case management workflow** with multiple decision points
- **Parallel execution** with fork/join gateways
- **Conditional subprocess** (social work assessment)
- **Timer-based reminders** and deadlines
- **Exception handling** and error paths

### Data Flow
- **Business objects linked to process** (which tasks use which data)
- **Data transformation** between process steps
- **Input/output mapping** for tasks
- **Data validation** at decision points

### Organizational Modeling
- **Role-based task assignment** (5 distinct roles)
- **Delegation levels** (Service Officer vs Delegate authority)
- **Swim lane organization** by actor
- **Handoff points** between actors

## Next Steps After This Lab

1. **Explore Other Patterns**
   - Linear approval workflows
   - Multi-department processes
   - Event-driven processes
   - Integration-heavy processes

2. **Customize the Process**
   - Modify business rules
   - Add additional steps
   - Change decision logic
   - Add more actors

3. **Create Your Own Processes**
   - Use your organization's business documents
   - Apply learned patterns
   - Build your process library

4. **Advanced BPMN Features**
   - Error handling and compensation
   - Escalation and SLA management
   - Complex data transformations
   - External system integrations

## Comparison with Widget Labs

| Aspect | Widget Labs | Business Blueprint Lab |
|--------|-------------|------------------------|
| **Focus** | UI Components | Business Processes |
| **Input** | Widget requirements | Business documents |
| **Output** | Coach widgets (HTML/CSS/JS) | Business objects + BPMN |
| **Mode** | BAW Coach Widget | BAW Blueprint Parser |
| **Tools** | Widget packaging | BPMN_tools Python scripts |
| **Complexity** | Visual design + interactions | Process logic + data flow |
| **Deployment** | TWX with widgets | TWX with processes + data |

## Why This Lab Matters

### For Business Analysts
- **Bridge business and IT** - Transform requirements into technical artifacts
- **Rapid prototyping** - Model processes quickly for stakeholder review
- **Documentation** - Generate visual diagrams from business documents
- **Consistency** - Ensure process models match business requirements

### For Developers
- **Faster development** - Generate BPMN from configs instead of manual modeling
- **Version control** - Track process changes in readable JSON format
- **Automation** - Integrate process generation into CI/CD pipelines
- **Quality** - Validation ensures correct BPMN structure

### For Architects
- **Standardization** - Consistent process modeling approach
- **Reusability** - Config patterns can be reused across projects
- **Integration** - Link business objects to processes
- **Governance** - Traceable from business requirements to implementation

## Resources and References

### Documentation
- [BAW Blueprint Parser Mode Guide](../../docs/BAW_BLUEPRINT_PARSER_MODE.md)
- [BPMN Tools README](../../BPMN_tools/README.md)
- [BPMN Config Schema Design](../../BPMN_tools/CONFIG_SCHEMA_DESIGN.md)
- [BPMN Tools User Guide](../../BPMN_tools/USER_GUIDE.md)
- [LLM Usage Guide](../../BPMN_tools/LLM_USAGE_GUIDE.md)

### IBM Documentation
- [IBM BAW Documentation](https://www.ibm.com/docs/en/baw)
- [BAW Process Designer Guide](https://www.ibm.com/docs/en/baw/latest?topic=designer-process)
- [BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)

### Tools
- [bpmn.io](https://bpmn.io/) - BPMN viewer and modeler
- [Mermaid Live Editor](https://mermaid.live/) - Mermaid diagram viewer

### Example Processes
- See `BPMN_tools/CONFIG_SCHEMA_DESIGN.md` for additional config examples
- Linear flow, approval flow, parallel flow, swimlane flow patterns

---

## Ready to Start?

Proceed to the [Hands-On Lab Guide](Parse_Business_Documents_HandsOn_Lab.md) to begin building your first document-to-BPMN solution!

---

**Version**: 1.0  
**Last Updated**: May 2026  
**IBM BAW Compatibility**: v18.0+  
**Python Version**: 3.8+  
**Bob Version**: Latest with BAW Blueprint Parser mode

---

**Lab Author**: IBM Client Engineering  
**Domain Expert**: Services Australia (Case Management)  
**Technical Review**: BAW Development Team