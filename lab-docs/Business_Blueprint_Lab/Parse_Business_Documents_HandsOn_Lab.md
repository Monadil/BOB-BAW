# Business Document to BPMN Process - Hands-On Lab Guide

## Lab Overview

In this hands-on lab, you'll transform a business blueprint document into a complete IBM Business Automation Workflow (BAW) solution using Bob's specialized modes and config-driven BPMN generation. This lab demonstrates the complete workflow from document analysis to deployed process.

**Duration**: 90 minutes  
**Difficulty**: Intermediate to Advanced

---

## Part 1: Lab Setup (10 minutes)

### Step 1.1: Verify Bob Configuration

Ensure Bob is configured with the required modes:

1. Open VS Code with Bob extension
2. Check that Bob has access to these modes:
   - 📘 **BAW Blueprint Parser Mode** (`baw-blueprint-parser`)
   - 📦 **BAW Package Manager Mode** (`baw-package-manager`)

3. Verify your workspace is the BAW repository:
   ```
   /path/to/BOB-BAW/
   ```

### Step 1.2: Verify Python Environment

Check that Python and required tools are available:

```bash
# Check Python version (3.8+ required)
python3 --version

# Navigate to BPMN_tools directory
cd BPMN_tools

# Verify generate_bpmn.py exists
ls -la generate_bpmn.py

# Return to project root
cd ..
```

### Step 1.3: Review Repository Structure

Familiarize yourself with the key directories:

```
BOB-BAW/
├── business-blueprints/          # Source business documents
│   └── CarerPayment_CaseManagement.md  # Our lab document
├── business-objects/             # Generated business objects
│   ├── generated/               # Business object JSON files
│   ├── catalogs/                # Business object catalogs
│   └── discovery/               # Discovery reports
├── BPMN_tools/                  # BPMN generation tools
│   ├── configs/                 # BPMN config JSON files
│   ├── output/                  # Generated BPMN XML files
│   ├── diagrams/                # Mermaid diagrams
│   ├── generate_bpmn.py         # Main generation script
│   └── CONFIG_SCHEMA_DESIGN.md  # Config schema reference
├── output/                      # TWX toolkit packages
└── lab-docs/                    # Lab documentation
    └── Business_Blueprint_Lab/  # This lab
```

### Step 1.4: Review the Business Blueprint Document

Open and review the source document:

```bash
# Open the business blueprint document
code business-blueprints/CarerPayment_CaseManagement.md
```

**Key sections to note**:
- **Process Overview**: Carer Payment application review process
- **Key Actors**: 5 roles (Customer, Service Officer, Social Worker, Medical Team, Delegate)
- **Process Steps**: 10 detailed steps from application to closure
- **Business Rules**: Eligibility criteria, timeframes, thresholds
- **Decision Points**: Eligibility gateway, evidence sufficiency, approval decision
- **Parallel Flows**: Medical evidence + financial assessment (concurrent)

**Understanding the Scenario**:
- **Domain**: Government services - social welfare
- **Process Type**: Case management with 49-day SLA
- **Complexity**: Multiple actors, parallel execution, conditional paths
- **Expected Outputs**: 5 business objects + 1 BPMN process

---

## Part 2: Parse Business Document with Bob (25 minutes)

### Step 2.1: Switch to BAW Blueprint Parser Mode

**Prompt to Bob**:
```
Switch to BAW Blueprint Parser mode
```

Bob will activate the specialized mode for document parsing and business modeling.

### Step 2.2: Request Document Parsing

**Prompt to Bob**:
```
Parse the business blueprint document at business-blueprints/CarerPayment_CaseManagement.md

Please:
1. Extract all business entities and generate business object JSON files
2. Generate a BPMN configuration file for the Carer Payment Review Process
3. Create a Mermaid diagram for process visualization
4. Generate a discovery report documenting entities and assumptions
5. Create a catalog file for Services Australia context
6. Register business objects with deterministic class IDs

The process should include:
- All 10 process steps described in the document
- 5 swim lanes for the different actors
- Parallel gateway for concurrent medical evidence and financial assessment
- Exclusive gateways for decision points (eligibility, evidence sufficiency, approval)
- Timer events for the 21-day evidence deadline and 14-day reminder
- Milestones for process phases (Intake, Assessment, Decision, Notification)
- Proper element IDs following the config schema design
```

### Step 2.3: Review Generated Business Objects

Bob will generate business object files. Review them:

```bash
# List generated business objects
ls -la business-objects/generated/

# Expected files:
# - CarerPaymentApplication.json
# - CareReceiver.json
# - MedicalEvidence.json
# - FinancialAssessment.json
# - DecisionOutcome.json
```

**Open and review each business object**:

```bash
# Review the main application object
code business-objects/generated/CarerPaymentApplication.json
```

**What to look for**:
- ✅ Proper JSON structure with `name`, `namespace`, `fields`
- ✅ Field definitions with `name`, `type`, `isArray`, `isRequired`
- ✅ Relationships to other business objects (e.g., `careReceiver`, `medicalEvidence`)
- ✅ Enumerations for controlled vocabularies (e.g., `applicationStatus`, `decisionType`)
- ✅ Metadata including `description` and `classId`

**Example structure**:
```json
{
  "name": "CarerPaymentApplication",
  "namespace": "com.servicesaustralia.carerpayment",
  "classId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "description": "Main application entity for Carer Payment eligibility review",
  "fields": [
    {
      "name": "caseReferenceNumber",
      "type": "String",
      "isRequired": true,
      "description": "Unique case reference (format: CP-YYYY-NNNNNN)"
    },
    {
      "name": "applicationDate",
      "type": "Date",
      "isRequired": true,
      "description": "Date application was submitted"
    },
    {
      "name": "careReceiver",
      "type": "CareReceiver",
      "isRequired": true,
      "description": "Person receiving care"
    }
    // ... more fields
  ]
}
```

### Step 2.4: Review Discovery Report

Open the discovery report:

```bash
code business-objects/discovery/CarerPayment_discovery_report.md
```

**What to look for**:
- ✅ Summary of extracted entities
- ✅ Relationships between entities
- ✅ Identified enumerations
- ✅ Assumptions made during extraction
- ✅ Traceability to source document sections
- ✅ Recommendations for implementation

### Step 2.5: Review Business Object Catalog

Open the catalog file:

```bash
code business-objects/catalogs/services-australia-catalog.json
```

**What to look for**:
- ✅ Catalog metadata (name, description, context)
- ✅ List of business objects in this catalog
- ✅ Relationships between objects
- ✅ Version information

**Example structure**:
```json
{
  "catalogName": "Services Australia - Carer Payment",
  "catalogId": "services-australia-carer-payment",
  "description": "Business objects for Carer Payment application processing",
  "businessContext": "Social Services - Carer Support Programs",
  "version": "1.0",
  "businessObjects": [
    {
      "name": "CarerPaymentApplication",
      "classId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "description": "Main application entity"
    }
    // ... more objects
  ]
}
```

### Step 2.6: Verify Class ID Registration

Check that business objects have been registered with deterministic class IDs:

```bash
# Check if class IDs are present in business object files
grep -r "classId" business-objects/generated/
```

**Expected output**: Each business object should have a unique `classId` field.

---

## Part 3: Generate BPMN Configuration (20 minutes)

### Step 3.1: Review Generated BPMN Config

Bob should have generated a BPMN configuration file. Open it:

```bash
code BPMN_tools/configs/carer_payment_review_process.json
```

**What to look for**:

#### Process Section
```json
{
  "process": {
    "id": "proc-carer-payment-review",
    "name": "Carer Payment Eligibility Review Process",
    "description": "Complete workflow for reviewing Carer Payment applications",
    "version": "1.0"
  }
}
```

#### Roles Section (5 actors)
```json
{
  "roles": [
    {"id": "role-customer", "name": "Customer"},
    {"id": "role-service-officer", "name": "Service Officer"},
    {"id": "role-social-worker", "name": "Social Worker"},
    {"id": "role-medical-team", "name": "Medical Assessment Team"},
    {"id": "role-delegate", "name": "Delegate"}
  ]
}
```

#### Milestones Section (4 phases)
```json
{
  "milestones": [
    {"id": "ms-intake", "name": "Application Intake"},
    {"id": "ms-assessment", "name": "Assessment"},
    {"id": "ms-decision", "name": "Decision"},
    {"id": "ms-notification", "name": "Notification"}
  ]
}
```

#### Elements Section (tasks, gateways, events)
Look for:
- ✅ Start event (`elem-start-001`)
- ✅ User tasks for manual activities (e.g., `elem-task-review-application`)
- ✅ Service tasks for automated activities (e.g., `elem-task-validate-identity`)
- ✅ Exclusive gateways for decisions (e.g., `elem-gateway-eligibility`)
- ✅ Parallel gateways for concurrent execution (e.g., `elem-gateway-fork-assessment`)
- ✅ Timer events for deadlines (e.g., `elem-timer-evidence-deadline`)
- ✅ End events (`elem-end-approved`, `elem-end-rejected`)

#### Flows Section (sequence flows)
Look for:
- ✅ Connections between elements (`source_id` → `target_id`)
- ✅ Conditional flows from gateways with `condition` expressions
- ✅ Named flows for clarity (e.g., "Approved", "Rejected")

#### Lanes Section (swim lanes)
Look for:
- ✅ 5 lanes corresponding to the 5 roles
- ✅ Elements assigned to appropriate lanes via `flowNodeRefs`

### Step 3.2: Validate Config Structure

Check that the config follows the schema:

**Validation checklist**:
- ✅ All required sections present (process, roles, elements, flows)
- ✅ All element IDs are unique
- ✅ All `source_id` and `target_id` references exist in elements
- ✅ All `role_id` references exist in roles
- ✅ All `milestone_id` references exist in milestones
- ✅ At least one start event and one end event
- ✅ All elements are connected (no orphaned nodes)
- ✅ Gateways have multiple outgoing flows

### Step 3.3: Review Mermaid Diagram

Open the Mermaid diagram:

```bash
code BPMN_tools/diagrams/carer_payment_review_process.md
```

**What to look for**:
- ✅ Visual representation of the process flow
- ✅ Swim lanes for different actors
- ✅ Decision points (diamonds)
- ✅ Parallel execution (fork/join)
- ✅ Start and end events

**View the diagram**:
1. Copy the Mermaid code
2. Open [Mermaid Live Editor](https://mermaid.live/)
3. Paste the code to visualize the process

**Expected visualization**:
- 5 horizontal swim lanes (one per actor)
- Sequential flow from left to right
- Parallel gateway showing concurrent medical evidence + financial assessment
- Decision gateways for eligibility and approval
- Clear start and end points

### Step 3.4: Understand Config-to-BPMN Mapping

Review how config elements map to BPMN:

| Config Element | BPMN Element | Example |
|----------------|--------------|---------|
| `startEvent` | Start Event (circle) | Application received |
| `endEvent` | End Event (bold circle) | Case closed |
| `userTask` | User Task (rounded rectangle) | Review application |
| `serviceTask` | Service Task (rounded rectangle with gear) | Validate identity |
| `exclusiveGateway` | Exclusive Gateway (diamond) | Eligibility check |
| `parallelGateway` | Parallel Gateway (diamond with +) | Fork/join concurrent tasks |
| `timerEvent` | Timer Event (circle with clock) | 21-day deadline |
| `sequenceFlow` | Sequence Flow (arrow) | Connects elements |
| `lane` | Swim Lane (horizontal band) | Groups tasks by actor |
| `milestone` | Milestone (IBM extension) | Process phase marker |

---

## Part 4: Generate BPMN XML (15 minutes)

### Step 4.1: Run BPMN Generation Script

Use the Python script to generate BPMN XML from the config:

```bash
# Navigate to BPMN_tools directory
cd BPMN_tools

# Generate BPMN XML
python3 generate_bpmn.py \
  configs/carer_payment_review_process.json \
  output/carer_payment_review_process.bpmn

# Return to project root
cd ..
```

**Expected output**:
```
✓ Config loaded successfully
✓ Validation passed (0 errors, 0 warnings)
✓ Generating IBM BAW BPMN...
✓ Generating Standard BPMN 2.0 preview...
✓ BPMN files generated successfully

Files created:
- output/carer_payment_review_process.bpmn (IBM BAW version)
- output/carer_payment_review_process-preview.bpmn (Standard BPMN 2.0)

Summary:
- Process: Carer Payment Eligibility Review Process
- Elements: 25 (10 tasks, 3 gateways, 2 events, 10 flows)
- Roles: 5
- Lanes: 5
- Milestones: 4
```

### Step 4.2: Review Generated BPMN Files

Two BPMN files are generated:

#### IBM BAW Version
```bash
code BPMN_tools/output/carer_payment_review_process.bpmn
```

**Features**:
- ✅ Full BPMN 2.0 XML structure
- ✅ IBM BPM extensions (milestones)
- ✅ IBM-specific namespaces
- ✅ Ready for direct import into IBM BAW
- ✅ Includes all process elements with proper IDs

**Key XML sections**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
             xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
             xmlns:ibm="http://www.ibm.com/xmlns/bpm/20100524/model"
             ...>
  <process id="proc-carer-payment-review" name="Carer Payment Eligibility Review Process">
    <!-- Start Event -->
    <startEvent id="elem-start-001" name="Application Received"/>
    
    <!-- User Tasks -->
    <userTask id="elem-task-001" name="Validate Application">
      <performer>role-service-officer</performer>
    </userTask>
    
    <!-- Gateways -->
    <exclusiveGateway id="elem-gateway-001" name="Eligibility Check"/>
    
    <!-- Sequence Flows -->
    <sequenceFlow id="flow-001" sourceRef="elem-start-001" targetRef="elem-task-001"/>
    
    <!-- ... more elements -->
  </process>
  
  <!-- Lanes -->
  <laneSet>
    <lane id="lane-service-officer" name="Service Officer">
      <flowNodeRef>elem-task-001</flowNodeRef>
    </lane>
    <!-- ... more lanes -->
  </laneSet>
</definitions>
```

#### Standard BPMN 2.0 Version
```bash
code BPMN_tools/output/carer_payment_review_process-preview.bpmn
```

**Features**:
- ✅ Pure BPMN 2.0 standard (no IBM extensions)
- ✅ Compatible with generic BPMN viewers (bpmn.io, Red Hat)
- ✅ Perfect for documentation and sharing
- ✅ Same process structure as IBM version

### Step 4.3: Validate BPMN Structure

Check the BPMN files for correctness:

```bash
# Check file sizes (should be substantial XML files)
ls -lh BPMN_tools/output/carer_payment_review_process*.bpmn

# Verify XML structure
head -20 BPMN_tools/output/carer_payment_review_process.bpmn
```

**Validation checklist**:
- ✅ Valid XML structure (proper opening/closing tags)
- ✅ BPMN namespace declarations
- ✅ Process element with correct ID and name
- ✅ All elements from config are present
- ✅ Sequence flows connect elements correctly
- ✅ Lanes contain appropriate elements

### Step 4.4: View BPMN in Viewer

Open the standard BPMN file in a viewer:

**Option 1: bpmn.io Online Viewer**
1. Go to [https://demo.bpmn.io/](https://demo.bpmn.io/)
2. Click "Open File"
3. Select `BPMN_tools/output/carer_payment_review_process-preview.bpmn`
4. View the visual process diagram

**Option 2: VS Code BPMN Extension** (if installed)
```bash
code BPMN_tools/output/carer_payment_review_process-preview.bpmn
```

**What to verify**:
- ✅ Process flows from start to end
- ✅ Swim lanes are properly organized
- ✅ Parallel gateway shows fork and join
- ✅ Decision gateways have multiple paths
- ✅ All elements are connected
- ✅ No orphaned nodes

### Step 4.5: Understand Dual Generation

**Why two versions?**

| Aspect | IBM BAW Version | Standard BPMN 2.0 |
|--------|-----------------|-------------------|
| **Purpose** | Production deployment | Documentation & sharing |
| **Extensions** | IBM milestones, properties | None (pure standard) |
| **Compatibility** | IBM BAW only | Any BPMN 2.0 viewer |
| **Use Case** | Import to Process Designer | Share with stakeholders |
| **Namespaces** | IBM-specific included | Standard only |

**Key benefit**: Same config generates both versions, ensuring consistency!

---

## Part 5: Package and Deploy (15 minutes)

### Step 5.1: Switch to BAW Package Manager Mode

**Prompt to Bob**:
```
Switch to BAW Package Manager mode
```

Bob will activate the packaging and deployment mode.

### Step 5.2: Package Business Objects and Process

**Prompt to Bob**:
```
Package the following artifacts into a TWX toolkit:

Business Objects:
- CarerPaymentApplication
- CareReceiver
- MedicalEvidence
- FinancialAssessment
- DecisionOutcome

BPMN Process:
- carer_payment_review_process.bpmn (from BPMN_tools/output/)

Toolkit Details:
- Name: ServicesAustralia_CarerPayment
- Version: 1.0
- Description: Carer Payment application review process with supporting business objects
- Namespace: com.servicesaustralia.carerpayment

Please:
1. Scan and register all business objects with their class IDs
2. Include the BPMN process file
3. Generate the TWX package
4. Provide a summary of packaged artifacts
```

### Step 5.3: Review Package Contents

Bob will generate a TWX file. Verify it:

```bash
# Check the output directory
ls -lh output/

# Expected file:
# ServicesAustralia_CarerPayment_v1.0.twx
```

**Package contents** (Bob will provide summary):
- ✅ 5 business object definitions
- ✅ 1 BPMN process definition
- ✅ Metadata and manifest files
- ✅ Class ID registrations
- ✅ Namespace declarations

### Step 5.4: Deploy to BAW Server

**Prompt to Bob** (if you have BAW server access):
```
Deploy the ServicesAustralia_CarerPayment toolkit to the BAW server

Server details:
- Host: [your-baw-server]
- Port: [port]
- Username: [username]
- Password: [password]

Please:
1. Upload the TWX file
2. Install the toolkit
3. Verify installation status
4. Report any errors or warnings
```

**Alternative** (manual deployment):
1. Open IBM BAW Process Center
2. Navigate to "Process Apps" → "Toolkits"
3. Click "Import"
4. Select `output/ServicesAustralia_CarerPayment_v1.0.twx`
5. Click "Import"
6. Verify toolkit appears in the list

### Step 5.5: Verify in Process Designer

Open IBM BAW Process Designer and verify:

**Business Objects**:
1. Navigate to "Data" → "Business Objects"
2. Find "CarerPaymentApplication" and related objects
3. Verify fields and relationships

**BPMN Process**:
1. Navigate to "Processes"
2. Find "Carer Payment Eligibility Review Process"
3. Open in Process Designer
4. Verify:
   - ✅ All 10 process steps are present
   - ✅ 5 swim lanes are correctly organized
   - ✅ Parallel gateway for concurrent assessment
   - ✅ Decision gateways for eligibility and approval
   - ✅ Timer events for deadlines
   - ✅ Milestones for process phases

**Test Process Instantiation**:
1. Right-click on the process
2. Select "Run Process"
3. Verify process starts successfully
4. Check that business objects are available for data binding

### Step 5.6: Review Deployment Summary

Bob will provide a deployment summary. Review it:

**Expected summary**:
```
✓ Toolkit Deployment Successful

Toolkit: ServicesAustralia_CarerPayment v1.0
Server: [your-baw-server]
Status: Installed

Artifacts Deployed:
- Business Objects: 5
  • CarerPaymentApplication (classId: xxx)
  • CareReceiver (classId: xxx)
  • MedicalEvidence (classId: xxx)
  • FinancialAssessment (classId: xxx)
  • DecisionOutcome (classId: xxx)

- Processes: 1
  • Carer Payment Eligibility Review Process
    - Elements: 25
    - Roles: 5
    - Lanes: 5
    - Milestones: 4

Next Steps:
1. Open process in Process Designer
2. Configure service implementations
3. Design coach views for user tasks
4. Test process execution
5. Deploy to runtime environment
```

---

## Part 6: Review and Next Steps (5 minutes)

### Step 6.1: Summary of Artifacts Created

Review what you've accomplished:

**Source Document**:
- ✅ `business-blueprints/CarerPayment_CaseManagement.md` - Business blueprint document

**Business Objects** (5 files):
- ✅ `business-objects/generated/CarerPaymentApplication.json`
- ✅ `business-objects/generated/CareReceiver.json`
- ✅ `business-objects/generated/MedicalEvidence.json`
- ✅ `business-objects/generated/FinancialAssessment.json`
- ✅ `business-objects/generated/DecisionOutcome.json`

**Process Artifacts**:
- ✅ `BPMN_tools/configs/carer_payment_review_process.json` - BPMN configuration
- ✅ `BPMN_tools/output/carer_payment_review_process.bpmn` - IBM BAW BPMN
- ✅ `BPMN_tools/output/carer_payment_review_process-preview.bpmn` - Standard BPMN 2.0
- ✅ `BPMN_tools/diagrams/carer_payment_review_process.md` - Mermaid diagram

**Documentation**:
- ✅ `business-objects/discovery/CarerPayment_discovery_report.md` - Discovery report
- ✅ `business-objects/catalogs/services-australia-catalog.json` - Business object catalog

**Deployment Package**:
- ✅ `output/ServicesAustralia_CarerPayment_v1.0.twx` - TWX toolkit

### Step 6.2: Key Learnings

Reflect on what you've learned:

**Document Parsing**:
- ✅ How to use BAW Blueprint Parser mode to analyze business documents
- ✅ How AI extracts business entities and relationships
- ✅ How business objects are normalized to repository conventions
- ✅ How discovery reports document assumptions and traceability

**Process Modeling**:
- ✅ How to generate BPMN configuration from business requirements
- ✅ How to structure configs with roles, elements, flows, lanes, milestones
- ✅ How to model complex patterns (parallel flows, decision gateways)
- ✅ How to pre-define element IDs for deterministic generation

**Config-Driven Generation**:
- ✅ How Python tools generate BPMN XML from JSON configs
- ✅ How dual generation creates IBM BAW + Standard BPMN 2.0 versions
- ✅ How validation ensures correct BPMN structure
- ✅ How configs enable version control and automation

**Deployment**:
- ✅ How to package business objects and processes into TWX toolkits
- ✅ How to deploy toolkits to BAW servers
- ✅ How to verify deployment in Process Designer

### Step 6.3: Best Practices Learned

**Document Preparation**:
- ✅ Provide detailed business process descriptions
- ✅ Clearly identify actors and their responsibilities
- ✅ Document business rules and decision criteria
- ✅ Include exception handling scenarios
- ✅ Specify timeframes and SLAs

**Business Object Design**:
- ✅ Use descriptive names for entities and fields
- ✅ Define relationships between objects
- ✅ Identify enumerations for controlled vocabularies
- ✅ Document field purposes and constraints
- ✅ Organize objects by business context (catalogs)

**Process Modeling**:
- ✅ Use swim lanes to organize tasks by actor
- ✅ Use milestones to mark process phases
- ✅ Use parallel gateways for concurrent execution
- ✅ Use exclusive gateways for decision points
- ✅ Use timer events for deadline management
- ✅ Provide descriptive names for all elements

**Config Management**:
- ✅ Use consistent ID naming conventions (e.g., `elem-task-001`)
- ✅ Validate configs before generating BPMN
- ✅ Version control config files (JSON is git-friendly)
- ✅ Document config structure and patterns
- ✅ Reuse config patterns across projects

### Step 6.4: Advanced Scenarios

Now that you've completed the basic workflow, explore these advanced scenarios:

**Scenario 1: Modify the Process**
- Add a new step (e.g., "Quality Assurance Review")
- Add a new actor (e.g., "Quality Assurance Team")
- Modify decision logic (e.g., change eligibility thresholds)
- Add error handling paths

**Scenario 2: Create a Subprocess**
- Extract "Social Work Assessment" as a reusable subprocess
- Create a separate BPMN config for the subprocess
- Link the subprocess to the main process

**Scenario 3: Add Integration Points**
- Model external system calls (e.g., Medicare API)
- Add message events for asynchronous communication
- Model error handling for integration failures

**Scenario 4: Enhance Business Objects**
- Add validation rules to business objects
- Create calculated fields
- Add business object methods
- Model complex relationships (many-to-many)

**Scenario 5: Create Your Own Process**
- Choose a business process from your organization
- Create a business blueprint document
- Use Bob to parse and generate artifacts
- Deploy to your BAW environment

### Step 6.5: Troubleshooting Tips

**Issue: Config validation fails**
- **Solution**: Check that all referenced IDs exist (roles, milestones, elements)
- **Solution**: Verify all elements are connected (no orphaned nodes)
- **Solution**: Ensure gateways have multiple outgoing flows

**Issue: BPMN generation produces errors**
- **Solution**: Validate JSON syntax (use a JSON validator)
- **Solution**: Check that config follows schema in `CONFIG_SCHEMA_DESIGN.md`
- **Solution**: Verify Python version is 3.8+

**Issue: TWX package fails to import**
- **Solution**: Check that business object class IDs are unique
- **Solution**: Verify BPMN file is valid XML
- **Solution**: Ensure namespace is consistent across artifacts

**Issue: Process doesn't appear in Process Designer**
- **Solution**: Refresh the Process Designer view
- **Solution**: Check toolkit installation status
- **Solution**: Verify process is in the correct toolkit

### Step 6.6: Additional Resources

**Documentation**:
- [BAW Blueprint Parser Mode Guide](../../docs/BAW_BLUEPRINT_PARSER_MODE.md)
- [BPMN Tools README](../../BPMN_tools/README.md)
- [BPMN Config Schema Design](../../BPMN_tools/CONFIG_SCHEMA_DESIGN.md)
- [BPMN Tools User Guide](../../BPMN_tools/USER_GUIDE.md)
- [LLM Usage Guide](../../BPMN_tools/LLM_USAGE_GUIDE.md)

**IBM Documentation**:
- [IBM BAW Documentation](https://www.ibm.com/docs/en/baw)
- [BAW Process Designer Guide](https://www.ibm.com/docs/en/baw/latest?topic=designer-process)
- [BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)
- [BAW Business Objects Guide](https://www.ibm.com/docs/en/baw/latest?topic=objects-business)

**Tools**:
- [bpmn.io](https://bpmn.io/) - BPMN viewer and modeler
- [Mermaid Live Editor](https://mermaid.live/) - Mermaid diagram viewer
- [JSON Schema Validator](https://www.jsonschemavalidator.net/) - Validate JSON configs

**Example Configs**:
- See `BPMN_tools/CONFIG_SCHEMA_DESIGN.md` for more config examples
- Linear flow, approval flow, parallel flow, swimlane flow patterns

### Step 6.7: Next Steps

**Immediate Next Steps**:
1. ✅ Experiment with modifying the generated config
2. ✅ Regenerate BPMN and observe changes
3. ✅ Create coach views for user tasks
4. ✅ Configure service implementations
5. ✅ Test process execution in BAW

**Short-Term Goals**:
1. ✅ Create additional processes from your organization's documents
2. ✅ Build a library of reusable config patterns
3. ✅ Integrate BPMN generation into your CI/CD pipeline
4. ✅ Train team members on the workflow

**Long-Term Goals**:
1. ✅ Establish config-driven process modeling as standard practice
2. ✅ Create organization-specific config templates
3. ✅ Automate process generation from requirements documents
4. ✅ Build a process repository with version control

---

## Congratulations! 🎉

You've successfully completed the Business Document to BPMN Process lab!

You've learned how to:
- ✅ Parse business documents with AI assistance
- ✅ Generate business objects from business requirements
- ✅ Create BPMN configurations with proper structure
- ✅ Generate BPMN XML using config-driven approach
- ✅ Package and deploy complete solutions to BAW
- ✅ Understand the complete document-to-deployment workflow

**You're now ready to**:
- Transform your organization's business documents into BAW processes
- Use config-driven BPMN generation for faster development
- Apply best practices for business object and process modeling
- Leverage AI assistance for business analysis and modeling

---

**Lab Completion Time**: _____ minutes  
**Artifacts Created**: 13 files  
**Processes Deployed**: 1  
**Business Objects Deployed**: 5

---

**Feedback**: Please share your experience with this lab to help us improve it!

**Version**: 1.0  
**Last Updated**: May 2026  
**IBM BAW Compatibility**: v18.0+  
**Python Version**: 3.8+  
**Bob Version**: Latest with BAW Blueprint Parser mode

---

**Lab Author**: IBM Client Engineering  
**Domain Expert**: Services Australia (Case Management)  
**Technical Review**: BAW Development Team