# Business Document to BPMN Process - Hands-On Lab Guide

## Lab Overview

In this hands-on lab, you'll transform a business blueprint document into IBM Business Automation Workflow (BAW) artefacts using Bob's specialised modes and config-driven BPMN generation. This lab demonstrates the complete workflow from document analysis to BPMN generation, focusing on the Payment Accuracy Review (PAR) process from Services Australia.

**Duration**: 90 minutes  
**Difficulty**: Intermediate to Advanced

**What You'll Learn**:
- Parse business documents to extract process definitions and business objects
- Generate BPMN configuration files from business requirements
- Create BPMN XML files ready for BAW import
- Understand relationships between business objects and process activities
- Manually import BPMN processes into BAW Process Designer

**Source Document**: The Payment Accuracy Review process documentation was acquired from [Services Australia](https://www.servicesaustralia.gov.au/sites/default/files/2025-12/lex-82942-documents.pdf) and demonstrates a real-world government service process.

> Please ensure you have completed the [pre-requisites](pre-requisites.md) before starting this lab.


---


## Part 1: Lab Setup (10 minutes)

> Please ensure you have completed the [pre-requisites](pre-requisites.md) before starting this lab.


### Step 1.1: Verify Bob Configuration

Ensure Bob is configured with the required modes:

>> Add mode explorer, bob walkthrough
- bob best practices 

1. Open IBM Bob
2. Check that Bob has access to these modes:
   - 📘 **BAW Blueprint Parser Mode** (`baw-blueprint-parser`)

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

Familiarise yourself with the key directories:

```
BOB-BAW/
├── business-blueprints/          # Source business documents
│   └── Payment Accuracy Review.pdf  # Our lab document
├── business-objects/             # Generated business objects
│   ├── generated/               # Business object JSON files
│   ├── catalog/                 # Business object catalogues
│   └── reports/                 # Discovery reports
├── business-processes/          # Generated BPMN processes
│   ├── configs/                 # BPMN config JSON files
│   ├── ServicesAustralia/       # Generated BPMN XML files
│   └── catalog/                 # Process catalogues
├── BPMN_tools/                  # BPMN generation tools
│   ├── generate_bpmn.py         # Main generation script
│   └── CONFIG_SCHEMA_DESIGN.md  # Config schema reference
└── lab-docs/                    # Lab documentation
    └── Business_Blueprint_Lab/  # This lab
```

### Step 1.4: Review the Business Blueprint Document

Open and review the source document:

```bash
# Open the business blueprint document
code lab-docs/Business_Blueprint_Lab/Payment\ Accuracy\ Review.pdf
```

**Key sections to note**:
- **Process Overview**: Payment Accuracy Review (PAR) lifecycle management
- **Key Actors**: 5 roles (PAR Team Leader, Payment Accuracy Reviews Officer, Social Worker, Customer, System)
- **Process Phases**: 6 major phases from review initiation to finalisation
- **Business Rules**: Compliance requirements, timeframes, vulnerability checks
- **Decision Points**: Interview type, customer attendance, document completeness, suspension decisions
- **Parallel Flows**: Customer and third-party verification (concurrent)

**Understanding the Scenario**:
- **Domain**: Government services - payment accuracy and compliance
- **Process Type**: Case management with 4-8 week duration
- **Complexity**: Multiple actors, parallel execution, conditional paths, suspension/restoration logic
- **Expected Outputs**: 7 business objects + 1 BPMN process

**Reference the Completed Parsing**: Review [`PaymentAccuracyReviewProcess.md`](../../busines-processes/PaymentAccuracyReviewProcess.md) to see how key details were extracted from the source document, including:
- Process structure and phases
- Actor roles and responsibilities
- Decision gateways and conditions
- Business object usage patterns
- Integration points and business rules

---

## Part 2: Parse Business Document with Bob (25 minutes)

### Step 2.1: Switch to BAW Blueprint Parser Mode

**Prompt to Bob**:
```
Switch to BAW Blueprint Parser mode
```

Bob will confirm the mode switch and explain the capabilities of this mode.

### Step 2.2: Request Document Parsing

**Prompt to Bob**:
```
Parse the Payment Accuracy Review document in lab-docs/Business_Blueprint_Lab/Payment Accuracy Review.pdf 
and generate business objects and BPMN process configuration for the ServicesAustralia context.

Parse the business blueprint payment accuracy review

Please:
1. Extract all business objects and entities and generate business object JSON files, these should be sufficient to alow this to be implemented in BAW.
2. Generate a BPMN configuration file for the Payment Accuracy Review process
3. Create a Mermaid diagram for process visualisation
4. Generate a discovery report documenting entities and assumptions
5. Create a catalog file for Services Australia context

The process should include:
- All process steps described in the document
- Swim lanes for each of the different actors
- Exclusive gateways for decision points (eligibility, evidence sufficiency, approval)
- Milestones for process phases
- Proper element IDs following the config schema design
```

**What Bob Will Do**:
1. Read the PDF document
2. Extract business entities and their attributes
3. Identify process workflows and decision points
4. Generate business object JSON files
5. Create BPMN configuration file
6. Generate BPMN XML files (both IBM BAW and standard BPMN 2.0 versions)
7. Create catalogues and discovery reports

**Expected Processing Time**: 3-5 minutes

### Step 2.3: Review Generated Business Objects

Navigate to the generated business objects:

```bash
# List generated business objects (if any were created)
ls -la business-objects/generated/ServicesAustralia/
```

**Note**: In this lab, business objects may be referenced in the process but not generated as separate JSON files. The process documentation in [`PaymentAccuracyReviewProcess.md`](../../busines-processes/PaymentAccuracyReviewProcess.md) identifies the following business objects used in the process:

| Business Object | Purpose | Key Activities |
|----------------|---------|----------------|
| `PARReview` | Main process object tracking the entire review lifecycle | All activities - central data object |
| `Customer` | Customer information and eligibility details | Prepare for Interview, Conduct Interview, Reassess Entitlement |
| `Interview` | Interview scheduling and outcome details | Schedule Interview, Conduct Interview |
| `VerificationRequest` | Document and information verification requests | Request Verification, Verify Information |
| `Document` | Supporting documents and evidence | Verify and Validate Information |
| `PaymentSuspension` | Payment suspension and restoration details | Suspend Payment, Restore Payment |
| `ReviewOutcome` | Final review results and decisions | Finalise Review |

**Understanding Business Object Relationships**:

The business objects form a hierarchical data model that supports the process workflow:

1. **PARReview** (Root Object)
   - Contains: Customer reference, Interview details, VerificationRequest list, ReviewOutcome
   - Purpose: Central object that tracks the entire review from start to finish
   - Used by: All process activities as the main data container

2. **Customer** (Referenced Object)
   - Contains: Personal details, payment information, vulnerability indicators
   - Purpose: Stores customer-specific information needed for review
   - Used by: Interview preparation, conduct, and entitlement reassessment activities

3. **Interview** (Child Object)
   - Contains: Interview type, date/time, attendance status, notes
   - Purpose: Captures interview scheduling and outcomes
   - Used by: Interview scheduling and conduct activities

4. **VerificationRequest** (Collection)
   - Contains: Request type, target (customer/third party), status, documents
   - Purpose: Tracks verification requests and responses
   - Used by: Verification request and validation activities

5. **Document** (Referenced Object)
   - Contains: Document type, source, verification status
   - Purpose: Represents evidence and supporting documentation
   - Used by: Verification and validation activities

6. **PaymentSuspension** (Child Object)
   - Contains: Suspension date, reason, restoration date, status
   - Purpose: Tracks payment suspension and restoration events
   - Used by: Suspension and restoration activities

7. **ReviewOutcome** (Output Object)
   - Contains: Decision, changes identified, debt amount, completion date
   - Purpose: Captures final review results
   - Used by: Finalisation and quality check activities

**Data Flow Through Process**:
- **Initiation**: PARReview created with Customer reference
- **Interview Phase**: Interview object added to PARReview
- **Verification Phase**: VerificationRequest objects created, Document objects collected
- **Suspension Phase**: PaymentSuspension object created if needed
- **Finalisation**: ReviewOutcome object created with final decision

### Step 2.4: Review Discovery Report

If a discovery report was generated, review it:

```bash
# View discovery report (if generated)
code business-objects/reports/ServicesAustralia.discovery-report.md
```

The discovery report documents:
- Entities identified in the source document
- Assumptions made during parsing
- Ambiguities or incomplete information
- Mapping decisions

### Step 2.5: Review Business Object Catalogue

Check the generated catalogue:

```bash
# View context catalogue (if generated)
code business-objects/catalog/ServicesAustralia.catalog.json

# View master catalogue
code business-objects/catalog/master.catalog.json
```

The catalogue provides:
- List of all business objects in the context
- Metadata about each object
- Relationships between objects
- Version information

### Step 2.6: Verify Class ID Registration

Business objects are registered with unique class IDs for version control:

```bash
# Check registered business objects
cat toolkit_packager/baw_custom_types.json | grep -A 5 "ServicesAustralia"
```

**Note**: Class IDs are deterministic - the same object name and context always generate the same GUID.

---

## Part 3: Generate BPMN Configuration (20 minutes)

### Step 3.1: Review Generated BPMN Config

Open the generated BPMN configuration file:

```bash
code business-processes/configs/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn-config.json
```

This JSON file contains the complete process definition in a structured format that will be used to generate BPMN XML.

#### Process Section

```json
{
  "process": {
    "id": "proc-servicesaustralia-001",
    "name": "Payment Accuracy Review Process",
    "description": "Complete PAR lifecycle from selection to finalisation",
    "version": "1.0.0"
  }
}
```

**Key Points**:
- Unique process ID following naming convention
- Human-readable name
- Clear description of process scope

#### Roles Section (5 actors)

```json
{
  "roles": [
    {
      "id": "role-par-team-leader",
      "name": "PAR Team Leader",
      "type": "human",
      "description": "Distributes and assigns PAR reviews"
    },
    {
      "id": "role-paro",
      "name": "Payment Accuracy Reviews Officer",
      "type": "human",
      "description": "Conducts interviews and manages review process"
    },
    // ... additional roles
  ]
}
```

**Key Points**:
- Each role has unique ID
- Role types: human or system
- Clear responsibility descriptions

#### Milestones Section (6 phases)

```json
{
  "milestones": [
    {
      "id": "ms-review-initiated",
      "name": "Review Initiated",
      "description": "PAR selection loaded and assigned"
    },
    {
      "id": "ms-interview-complete",
      "name": "Interview Complete",
      "description": "Customer interview conducted"
    },
    // ... additional milestones
  ]
}
```

**Key Points**:
- Milestones mark major process phases
- Used for progress tracking in BAW
- Aligned with business process stages

#### Elements Section (tasks, gateways, events)

The elements section contains all BPMN elements:
- **Start Event**: Process initiation point
- **User Tasks**: Human-performed activities (e.g., "Conduct Interview")
- **Service Tasks**: System-automated activities (e.g., "Send Review Initiation Letter")
- **Exclusive Gateways**: Decision points (e.g., "Interview Type Decision")
- **Parallel Gateways**: Concurrent execution (e.g., parallel verification)
- **End Events**: Process completion points

Each element has:
- Unique ID (e.g., `elem-task-1`, `elem-gateway-1`)
- Type (userTask, serviceTask, exclusiveGateway, etc.)
- Name (human-readable label)
- Assignee (role responsible)
- Incoming/outgoing flows

#### Flows Section (sequence flows)

```json
{
  "flows": [
    {
      "id": "flow-1",
      "sourceRef": "elem-start-1",
      "targetRef": "elem-task-1"
    },
    {
      "id": "flow-5",
      "name": "Face-to-Face",
      "sourceRef": "elem-gateway-1",
      "targetRef": "elem-task-3",
      "conditionExpression": "${interviewType == 'FACE_TO_FACE'}"
    }
  ]
}
```

**Key Points**:
- Flows connect elements
- Conditional flows have expressions
- Flow IDs are sequential

#### Lanes Section (swim lanes)

```json
{
  "lanes": [
    {
      "id": "lane-role-par-team-leader",
      "name": "PAR Team Leader",
      "flowNodeRefs": ["elem-task-1", "elem-task-2"]
    }
  ]
}
```

**Key Points**:
- Lanes group activities by role
- Visual organisation in BPMN diagram
- Each lane references specific elements

### Step 3.2: Validate Config Structure

The config follows the schema defined in [`BPMN_tools/CONFIG_SCHEMA_DESIGN.md`](../../BPMN_tools/CONFIG_SCHEMA_DESIGN.md).

**Validation Checklist**:
- ✅ All required sections present (process, roles, elements, flows)
- ✅ All IDs follow naming conventions
- ✅ No duplicate IDs
- ✅ All flow references point to existing elements
- ✅ All task assignees reference existing roles
- ✅ Gateway outgoing flows have conditions

### Step 3.3: Review Mermaid Diagram

Open the process documentation to see the Mermaid diagram:

```bash
code busines-processes/PaymentAccuracyReviewProcess.md
```

The Mermaid diagram provides a visual representation of the process flow, showing:
- Swim lanes for each actor
- Sequential flow of activities
- Decision points (gateways)
- Parallel execution paths
- Start and end events

**Diagram Features**:
- Green nodes: Start events
- Pink nodes: End events
- Yellow nodes: Decision gateways
- Blue rectangles: Tasks
- Subgraphs: Swim lanes for actors

### Step 3.4: Understand Config-to-BPMN Mapping

The JSON config maps directly to BPMN XML elements:

| Config Element | BPMN XML Element | Purpose |
|---------------|------------------|---------|
| `process` | `<bpmn2:process>` | Process definition |
| `roles` | `<bpmn2:participant>` | Process participants |
| `milestones` | `<ibm:milestone>` | IBM BAW milestones |
| `elements[type=startEvent]` | `<bpmn2:startEvent>` | Process start |
| `elements[type=userTask]` | `<bpmn2:userTask>` | Human tasks |
| `elements[type=serviceTask]` | `<bpmn2:serviceTask>` | System tasks |
| `elements[type=exclusiveGateway]` | `<bpmn2:exclusiveGateway>` | XOR decisions |
| `elements[type=parallelGateway]` | `<bpmn2:parallelGateway>` | AND splits/joins |
| `elements[type=endEvent]` | `<bpmn2:endEvent>` | Process end |
| `flows` | `<bpmn2:sequenceFlow>` | Flow connections |
| `lanes` | `<bpmn2:lane>` | Swim lanes |

**Why Config-Driven?**:
- Separates business logic (GenAI) from XML generation (Python)
- Enables validation before BPMN generation
- Provides human-readable process definition
- Supports version control and diff comparison

---

## Part 4: Generate BPMN XML (15 minutes)

### Step 4.1: Run BPMN Generation Script

The BPMN generation was automatically performed by Bob during parsing. Verify the generated files:

```bash
# List generated BPMN files
ls -la business-processes/ServicesAustralia/

# You should see:
# - PaymentAccuracyReviewProcess.bpmn (IBM BAW version)
# - PaymentAccuracyReviewProcess-preview.bpmn (Standard BPMN 2.0)
```

**Manual Generation** (if needed):

```bash
# Navigate to BPMN_tools
cd BPMN_tools

# Generate BPMN from config
python3 generate_bpmn.py \
  ../business-processes/configs/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn-config.json \
  ../business-processes/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn

# Return to project root
cd ..
```

**What the Script Does**:
1. Reads the JSON config file
2. Validates the config structure
3. Generates IBM BAW BPMN XML with extensions
4. Generates standard BPMN 2.0 XML for preview
5. Saves both files to the output directory

### Step 4.2: Review Generated BPMN Files

#### IBM BAW Version

Open the IBM BAW BPMN file:

```bash
code business-processes/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn
```

**Key Features**:
- Full BPMN 2.0 compliance
- IBM BAW-specific extensions (`ibm:` namespace)
- Milestone definitions for tracking
- Process variables and data associations
- Ready for direct import into BAW Process Designer

**IBM Extensions**:
```xml
<ibm:milestone id="ms-review-initiated" name="Review Initiated">
  <ibm:description>PAR selection loaded and assigned</ibm:description>
</ibm:milestone>
```

**Process Structure**:
```xml
<bpmn2:process id="proc-servicesaustralia-001" name="Payment Accuracy Review Process">
  <bpmn2:startEvent id="elem-start-1" name="Start: PAR Selection Loaded">
    <bpmn2:outgoing>flow-1</bpmn2:outgoing>
  </bpmn2:startEvent>
  
  <bpmn2:userTask id="elem-task-1" name="Distribute Selection Lists">
    <bpmn2:incoming>flow-1</bpmn2:incoming>
    <bpmn2:outgoing>flow-2</bpmn2:outgoing>
    <bpmn2:performer>role-par-team-leader</bpmn2:performer>
  </bpmn2:userTask>
  
  <!-- Additional elements... -->
</bpmn2:process>
```

#### Standard BPMN 2.0 Version

Open the preview BPMN file:

```bash
code business-processes/ServicesAustralia/PaymentAccuracyReviewProcess-preview.bpmn
```

**Key Features**:
- Pure BPMN 2.0 standard (no IBM extensions)
- Compatible with generic BPMN viewers (bpmn.io, Camunda Modeler)
- Useful for documentation and sharing
- Same process structure without BAW-specific features

**Use Cases**:
- Preview in online BPMN viewers
- Share with stakeholders without BAW access
- Documentation and training materials
- Process analysis and optimisation

### Step 4.3: Validate BPMN Structure

Check that the BPMN is well-formed:

```bash
# Validate XML structure
xmllint --noout business-processes/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn

# If valid, no output is shown
# If invalid, errors will be displayed
```

**Validation Points**:
- ✅ Valid XML syntax
- ✅ BPMN 2.0 schema compliance
- ✅ All element IDs are unique
- ✅ All flow references are valid
- ✅ Process has at least one start and end event
- ✅ All tasks have assignees
- ✅ Gateway conditions are properly defined


---

## Part 5: Manual BPMN Import to BAW (20 minutes)


### Step 5.1: Access BAW Process Designer

1. Open your web browser
2. Navigate to your BAW Process Designer URL:
   ```
   https://your-baw-server:9443/ProcessDesigner
   ```
3. Log in with your credentials

### Step 5.3: Import BPMN Process

**Step-by-Step Import**:

1. **Navigate to Processes**:
   - In Process Designer, click on the "Processes" tab
   - This shows all existing processes in your Process App

2. **Import Process**:
   - Click the "+" button or "Import" option
   - Select "Import from BPMN"
   - Click "Choose File" or drag-and-drop
![](../images/import1.png)

3. **Select BPMN File**:
   - Browse to `business-processes/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn`
   - Select the .bpmn file
   - Click "Open"
![](../images/import%202.png)

6. **Complete Import**:
   - Click "Import"
   - Wait for import to complete 
   - Review any warnings or messages

### Step 5.4: Verify Imported Process

After import, verify the process in Process Designer:

You should see something similar to: 
![](../images/import%203.png)

**Check Process Structure**:
1. Open the imported process
2. Verify swim lanes are present:
   - PAR Team Leader
   - Payment Accuracy Reviews Officer
   - Social Worker
   - Customer
   - System

3. Verify key activities:
   - Distribute Selection Lists
   - Conduct Interview
   - Request Verification
   - Suspend Payment
   - Reassess Entitlement
   - Finalise Review

4. Verify decision gateways:
   - Interview Type Decision
   - Customer Attended?
   - All Documents Received?
   - Changes Identified?
   - Debt Identified?

5. Verify milestones:
   - Review Initiated
   - Interview Complete
   - Verification Complete
   - Suspension Resolved
   - Reassessment Complete
   - Review Finalised

**Check Process Properties**:
1. Click on the process canvas (not on any element)
2. View process properties:
   - **Name**: Payment Accuracy Review Process
   - **ID**: proc-servicesaustralia-001
   - **Version**: 1.0.0
   - **Description**: Complete PAR lifecycle from selection to finalisation

### Step 5.5: Configure Business Objects (Manual)

Since business objects were not automatically packaged, you'll need to create them manually in BAW:

**Create Business Objects**:

1. **Navigate to Data**:
   - In Process Designer, click on the "Data" tab
   - Click "Business Objects"

2. **Create PARReview Object**:
   - Click "+" to create new business object
   - Name: `PARReview`
   - Add fields based on process requirements:
     - `reviewId` (String)
     - `customerId` (String)
     - `status` (String)
     - `assignedOfficer` (String)
     - `interviewDate` (Date)
     - `outcome` (String)

3. **Create Supporting Objects**:
   - Repeat for: `Customer`, `Interview`, `VerificationRequest`, `Document`, `PaymentSuspension`, `ReviewOutcome`
   - Reference the business object relationships documented in Part 2, Step 2.3

4. **Link to Process**:
   - Open the imported process
   - For each activity, configure input/output variables
   - Map to the business objects you created

**Business Object Configuration Example**:

For the "Conduct Interview" activity:
- **Input Variables**:
  - `parReview` (PARReview) - Main review object
  - `customer` (Customer) - Customer details
- **Output Variables**:
  - `interview` (Interview) - Interview outcome
  - `parReview` (PARReview) - Updated review object

### Step 5.6: Test Process in Playback

**Run Process Playback**:

1. **Start Playback**:
   - Click the "Playback" button in Process Designer
   - This simulates process execution without deploying

2. **Execute Activities**:
   - Start the process
   - Complete each activity in sequence
   - Make decisions at gateways
   - Observe process flow

3. **Verify Behaviour**:
   - Check that swim lanes route correctly
   - Verify gateway conditions work as expected
   - Confirm milestones are reached
   - Test parallel flows (verification phase)

4. **Review Playback Results**:
   - Check process completed successfully
   - Review activity completion order
   - Verify data flow between activities

### Step 5.7: Deployment Considerations

**Before Deploying to Production**:

1. **Complete Business Object Configuration**:
   - Ensure all business objects are created
   - Configure all activity variables
   - Test data flow thoroughly

2. **Configure Services** (if needed):
   - External system integrations
   - Email notifications
   - Document management

3. **Set Up User Groups**:
   - Map roles to BAW user groups:
     - PAR Team Leader → `PAR_TeamLeaders`
     - Payment Accuracy Reviews Officer → `PAR_Officers`
     - Social Worker → `SocialWorkers`

4. **Configure Process Settings**:
   - Due dates and SLAs
   - Escalation rules
   - Notification preferences

5. **Deploy to Process Server**:
   - Create snapshot
   - Deploy to test environment
   - Perform user acceptance testing
   - Deploy to production

---

## Part 6: Review and Next Steps (10 minutes)

### Step 6.1: Summary of Artefacts Created

**Generated Files**:

```
business-processes/
├── configs/ServicesAustralia/
│   └── PaymentAccuracyReviewProcess.bpmn-config.json  # Process configuration
├── ServicesAustralia/
│   ├── PaymentAccuracyReviewProcess.bpmn              # IBM BAW BPMN
│   ├── PaymentAccuracyReviewProcess-preview.bpmn     # Standard BPMN 2.0
│   ├── PaymentAccuracyReviewProcess.bpmn.zip         # ZIP for import
│   └── PaymentAccuracyReviewProcess.md               # Process documentation
└── catalog/
    └── ServicesAustralia.process-catalog.json        # Process catalogue
```

**Documentation Files**:
- Process overview with Mermaid diagram
- Business object relationships
- Business rules and decision logic
- Integration points
- Exception handling scenarios

### Step 6.2: Key Learnings

**Document Parsing**:
- ✅ Bob can extract process definitions from business documents
- ✅ Business objects are identified and their relationships mapped
- ✅ Process phases and decision points are captured
- ✅ Actor roles and responsibilities are extracted

**BPMN Generation**:
- ✅ Config-driven approach separates business logic from XML generation
- ✅ Dual BPMN generation supports both BAW and generic viewers
- ✅ Milestones provide process tracking in BAW
- ✅ Swim lanes organise activities by role

**Manual Import Process**:
- ✅ BPMN files must be zipped for BAW import
- ✅ Business objects require manual configuration in BAW
- ✅ Process structure imports cleanly from BPMN
- ✅ Additional configuration needed for production deployment

### Step 6.3: Best Practices Learnt

**Document Preparation**:
- Clear process descriptions improve parsing accuracy
- Explicit actor roles help with swim lane generation
- Decision criteria should be well-defined
- Business rules should be documented separately

**BPMN Configuration**:
- Use consistent ID naming conventions
- Document all gateway conditions
- Link activities to business objects
- Include milestone definitions

**BAW Import**:
- Always use the IBM BAW version (not preview)
- Create business objects before linking to activities
- Test in playback before deployment
- Configure user groups and permissions

### Step 6.4: Advanced Scenarios

**Extending the Process**:

1. **Add Subprocess**:
   - Extract complex activities into reusable subprocesses
   - Example: "Medical Assessment" subprocess

2. **Add Integration**:
   - Connect to external systems
   - Example: Payment system integration for suspension/restoration

3. **Add Business Rules**:
   - Implement decision tables
   - Example: Eligibility determination rules

4. **Add Notifications**:
   - Email notifications at key milestones
   - SMS alerts for customer actions

**Process Optimisation**:

1. **Parallel Execution**:
   - Identify additional activities that can run concurrently
   - Reduce overall process duration

2. **Automation**:
   - Convert manual tasks to service tasks where possible
   - Example: Automated document verification

3. **Exception Handling**:
   - Add error boundary events
   - Implement compensation logic

### Step 6.5: Troubleshooting Tips

**Common Issues**:

1. **BPMN Import Fails**:
   - Verify ZIP file contains only the `.bpmn` file
   - Check BPMN XML is well-formed
   - Ensure process ID is unique in Process App

2. **Activities Not Showing in Swim Lanes**:
   - Check lane `flowNodeRefs` in config
   - Verify element IDs match between lanes and elements

3. **Gateway Conditions Not Working**:
   - Verify condition expressions are valid
   - Check variable names match business objects
   - Test in playback mode

4. **Milestones Not Appearing**:
   - Ensure using IBM BAW version (not preview)
   - Check milestone IDs are unique
   - Verify milestone placement in process flow

**Getting Help**:
- Review [`BPMN_tools/USER_GUIDE.md`](../../BPMN_tools/USER_GUIDE.md)
- Check [`BPMN_tools/CONFIG_SCHEMA_DESIGN.md`](../../BPMN_tools/CONFIG_SCHEMA_DESIGN.md)
- Consult BAW documentation for import issues

### Step 6.6: Additional Resources

**Documentation**:
- [BAW Blueprint Parser Mode Guide](../../docs/BAW_BLUEPRINT_PARSER_MODE.md)
- [BPMN Tools User Guide](../../BPMN_tools/USER_GUIDE.md)
- [Config Schema Design](../../BPMN_tools/CONFIG_SCHEMA_DESIGN.md)
- [Bob Modes Guide](../BOB_BAW_MODES_GUIDE.md)

**Example Processes**:
- Payment Accuracy Review Process (this lab)
- Simple Claim Submission (in BPMN_tools/examples/)

**External Resources**:
- [BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)
- [IBM BAW Documentation](https://www.ibm.com/docs/en/baw)
- [Services Australia](https://www.servicesaustralia.gov.au/)

### Step 6.7: Next Steps

**Immediate Next Steps**:
1. Complete business object configuration in BAW
2. Test process thoroughly in playback mode
3. Configure user groups and permissions
4. Set up integration points

**Future Enhancements**:
1. Add reporting and analytics
2. Implement process monitoring dashboards
3. Create process variants for different scenarios
4. Develop training materials for process users

**Related Labs**:
- **Coach Composer Lab**: Create user interfaces for process activities
- **Widget Development Lab**: Build custom UI components
- **Process Monitoring Lab**: Set up process analytics

---

## Congratulations! 🎉

You've successfully completed the Business Document to BPMN Process lab!

**What You Accomplished**:
- ✅ Parsed a real-world government process document
- ✅ Generated BPMN configuration from business requirements
- ✅ Created IBM BAW and standard BPMN 2.0 files
- ✅ Understood business object relationships and data flow
- ✅ Manually imported BPMN into BAW Process Designer
- ✅ Learnt the complete workflow from document to deployment

**Skills Acquired**:
- Document analysis and process extraction
- BPMN configuration and generation
- Business object modelling
- BAW Process Designer import procedures
- Process testing and validation

**Key Takeaways**:
1. **Config-Driven Approach**: Separating business logic (JSON config) from technical implementation (BPMN XML) enables better collaboration and validation
2. **Dual Generation**: Creating both IBM BAW and standard BPMN versions supports different use cases
3. **Business Object Relationships**: Understanding data flow through the process is crucial for successful implementation
4. **Manual Configuration**: While BPMN structure imports automatically, business objects and detailed configuration require manual setup in BAW

**Next Challenge**:
Try parsing a different business document and generating your own BPMN process. Consider processes from your own organisation or domain!

**Feedback**:
We'd love to hear about your experience with this lab. Share your feedback, questions, or suggestions for improvement.

---

**Lab Version**: 2.0  
**Last Updated**: 2026-05-26  
**Source Document**: [Services Australia - Payment Accuracy Review](https://www.servicesaustralia.gov.au/sites/default/files/2025-12/lex-82942-documents.pdf)  
**Process Reference**: [`PaymentAccuracyReviewProcess.md`](../../busines-processes/PaymentAccuracyReviewProcess.md)