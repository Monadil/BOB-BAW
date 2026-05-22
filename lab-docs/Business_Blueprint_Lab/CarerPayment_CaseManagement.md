# Services Australia - Carer Payment Application Review Process

## Business Document Summary

**Document Type**: Business Process Blueprint  
**Business Domain**: Social Services - Carer Support Programs  
**Process Name**: Carer Payment Eligibility Review Process  
**Version**: 1.0  
**Last Updated**: May 2026  
**Owner**: Services Australia - Carer Payment Division

---

## Executive Summary

This document describes the business process for reviewing and determining eligibility for Carer Payment applications in Australia. The Carer Payment is a financial support payment for people who provide full-time care to a person with a disability, severe medical condition, or who is frail aged.

**Process Objective**: Assess carer payment applications and determine eligibility within 49 days while ensuring accurate assessment of care requirements and financial circumstances.

**Key Metrics**:
- Target processing time: 49 days (90% compliance)
- First-time approval rate: 65%+ without additional evidence requests
- Customer satisfaction: 7.5/10 or higher
- Social work intervention rate: 15-20% of applications

---

## Business Context

### Purpose

When a customer applies for Carer Payment, Services Australia must:
1. Verify the customer's identity and residency status
2. Assess the care receiver's disability or medical condition
3. Evaluate the level of care being provided (constant care requirement)
4. Assess the customer's income and assets against eligibility thresholds
5. Make a determination on payment entitlement
6. Notify the customer of the decision with appropriate review rights

### Regulatory Framework

- **Social Security Act 1991** - Defines Carer Payment eligibility criteria
- **Social Security (Administration) Act 1999** - Processing requirements and timeframes
- **Privacy Act 1988** - Customer information handling
- **Disability Discrimination Act 1992** - Assessment fairness requirements

### Service Level Agreements

- **Standard Processing**: 49 days from application receipt to decision
- **Priority Processing**: 21 days for urgent financial hardship cases
- **Medical Evidence**: 21 days for treating doctor to provide medical report
- **Appeal Processing**: 28 days for internal review of decisions

---

## Process Trigger

The Carer Payment Eligibility Review Process is triggered when:

1. **New Application Submitted** via:
   - myGov online portal (70% of applications)
   - Phone application with Service Officer (20%)
   - In-person at service centre (10%)

2. **Application Includes**:
   - Customer details (applicant)
   - Care receiver details
   - Care circumstances description
   - Income and asset declaration
   - Consent for medical information release

---

## Key Actors and Roles

### 1. Customer (Applicant)
**Role**: Person applying for Carer Payment  
**Responsibilities**:
- Submit complete application
- Provide accurate information
- Respond to evidence requests
- Attend interviews if required
- Provide medical consent

**Systems Access**: myGov portal, phone channel, service centre

### 2. Service Officer
**Role**: Front-line staff conducting initial assessment  
**Responsibilities**:
- Validate identity and residency
- Check for duplicate applications
- Conduct initial eligibility screening
- Request additional evidence
- Coordinate with specialists
- Process straightforward applications

**Systems Access**: Centrelink master database, document management system, workflow system

**Delegation Level**: Can approve applications up to $50,000 annual payment value

### 3. Social Worker
**Role**: Specialist providing complex needs assessment  
**Responsibilities**:
- Interview customers with complex circumstances
- Assess caring load and family dynamics
- Identify vulnerable customers
- Recommend support services
- Document psychosocial factors
- Provide expert advice to delegates

**Systems Access**: Case management system, customer records, support service directory

**Delegation Level**: Advisory only, no approval authority

### 4. Medical Assessment Team
**Role**: Clinical specialists reviewing medical evidence  
**Responsibilities**:
- Review Carer Payment Medical Reports
- Assess disability/medical condition severity
- Determine constant care requirement (20+ hours/week)
- Evaluate Treatment and Health Care Card eligibility
- Request additional medical evidence if needed
- Provide clinical recommendations

**Systems Access**: Medical evidence repository, Medicare systems (read-only)

**Delegation Level**: Advisory only, no approval authority

### 5. Delegate (Decision Maker)
**Role**: Authorized decision-maker for payment approval  
**Responsibilities**:
- Review complete case file
- Make final eligibility determination
- Document decision reasoning
- Authorize payment commencement or rejection
- Ensure compliance with legislation
- Sign off on complex cases

**Systems Access**: Full system access, approval workflow, payment authorization

**Delegation Level**: Full authority for Carer Payment decisions

---

## Detailed Process Steps

### Step 1: Application Receipt & Validation

**Duration**: 1-2 business days  
**Actor**: Service Officer (System-assisted)

**Activities**:
1. System receives application via myGov, phone, or in-person channel
2. System generates unique case reference number (format: CP-YYYY-NNNNNN)
3. Service Officer validates customer identity using 100-point ID check
4. Verify Australian residency status (citizen or permanent resident)
5. Check for duplicate applications in last 12 months
6. Validate care receiver details against Centrelink records
7. Assign case to appropriate processing queue based on complexity

**Business Rules**:
- Identity must be verified before proceeding
- Duplicate applications within 12 months are rejected unless circumstances changed
- Non-residents are ineligible (immediate rejection)
- Incomplete applications are returned within 5 days

**System Actions**:
- Create case record in workflow system
- Send acknowledgment to customer via preferred channel
- Set 49-day processing deadline timer
- Flag priority cases (financial hardship, vulnerable customers)

**Outputs**:
- Validated application record
- Case reference number
- Initial eligibility flag (pass/fail/review)

---

### Step 2: Initial Eligibility Assessment

**Duration**: 2-3 business days  
**Actor**: Service Officer

**Activities**:
1. Review caring circumstances description
2. Verify care receiver is receiving qualifying payment or has qualifying disability
3. Check if customer is providing constant care (20+ hours per week)
4. Review income and asset declarations against thresholds
5. Identify complex cases requiring social worker referral
6. Document initial assessment findings

**Business Rules**:
- **Constant Care Threshold**: Minimum 20 hours per week of personal care
- **Income Test**: Single $336/fortnight, Couple $528/fortnight (combined)
- **Asset Test**: Applies standard Centrelink asset thresholds
- **Care Receiver Requirements**: Must have severe disability, medical condition, or be frail aged

**Complex Case Triggers** (require social work referral):
- Multiple care receivers
- Shared care arrangements
- Customer has disability themselves
- Domestic violence indicators
- Child protection concerns
- Homelessness or housing instability
- Mental health concerns

**Outputs**:
- Initial eligibility determination (eligible/ineligible/requires further assessment)
- Social work referral flag (if applicable)
- Evidence request list

---

### Step 3: Medical Evidence Collection (Parallel Process)

**Duration**: 21 days (with reminders)  
**Actor**: Service Officer (coordination), Medical Assessment Team (review)

**Activities**:
1. Generate Carer Payment Medical Report form (SA332)
2. Send form to customer with instructions for treating doctor
3. Set 21-day deadline for medical evidence return
4. Send reminder at day 14 if not received
5. Accept alternative evidence (Adult Disability Assessment Tool results if available)
6. Medical Assessment Team reviews submitted evidence
7. Request additional evidence if insufficient

**Business Rules**:
- Medical evidence must be less than 3 months old
- Treating doctor must complete SA332 form or equivalent
- Evidence must demonstrate:
  - Diagnosis of disability/medical condition
  - Functional impact on daily living
  - Need for constant care (20+ hours/week)
  - Expected duration (permanent or at least 12 months)

**Parallel Execution**: This step runs concurrently with Financial Assessment (Step 5)

**Exception Handling**:
- If no response after 21 days: Service Officer contacts customer directly
- If doctor refuses to complete form: Accept alternative medical evidence
- If evidence insufficient: Request specific additional information
- If urgent case: Expedite medical review (5-day turnaround)

**Outputs**:
- Completed Carer Payment Medical Report
- Medical Assessment Team recommendation
- Treatment and Health Care Card eligibility flag

---

### Step 4: Social Work Assessment (Conditional)

**Duration**: 5-10 business days  
**Actor**: Social Worker  
**Trigger**: Complex case flag from Step 2

**Activities**:
1. Review case file and initial assessment
2. Contact customer to schedule interview (phone or in-person)
3. Conduct comprehensive psychosocial assessment
4. Assess caring load and family dynamics
5. Identify support service needs
6. Document vulnerable circumstances
7. Provide recommendations to Service Officer and Delegate

**Assessment Areas**:
- Caring relationship and dynamics
- Customer's own health and wellbeing
- Financial hardship indicators
- Housing stability
- Family support networks
- Risk factors (domestic violence, child safety)
- Support service needs and referrals

**Business Rules**:
- Social work assessment is advisory only
- Must be completed before final decision if flagged
- Customer interview is mandatory for complex cases
- Assessment must address all identified risk factors

**Outputs**:
- Social work assessment report
- Support service referrals
- Risk mitigation recommendations
- Eligibility recommendation (advisory)

---

### Step 5: Financial Assessment (Parallel Process)

**Duration**: 3-5 business days  
**Actor**: Service Officer (System-assisted)

**Activities**:
1. Calculate customer's assessable income
2. Calculate customer's assessable assets
3. Apply income test thresholds
4. Apply asset test thresholds
5. Determine payment rate (if eligible)
6. Check for partnered customer adjustments
7. Calculate start date based on application date

**Business Rules**:
- **Income Test Thresholds** (2026 rates):
  - Single: $336 per fortnight (free area)
  - Couple: $528 per fortnight combined (free area)
  - Reduction: 50 cents per dollar over threshold

- **Asset Test Thresholds** (2026 rates):
  - Single homeowner: $314,000
  - Single non-homeowner: $566,000
  - Couple homeowner: $470,000
  - Couple non-homeowner: $722,000

- **Payment Rate** (2026):
  - Maximum rate: $1,116.30 per fortnight (single)
  - Partnered rate: $841.40 per fortnight (each)

**Parallel Execution**: This step runs concurrently with Medical Evidence Collection (Step 3)

**System Integrations**:
- Australian Taxation Office (income verification)
- Centrelink income and asset database
- Partner income assessment system

**Outputs**:
- Income test result (pass/fail)
- Asset test result (pass/fail)
- Calculated payment rate
- Payment start date

---

### Step 6: Care Load Assessment

**Duration**: 3-5 business days  
**Actor**: Medical Assessment Team

**Activities**:
1. Review all medical evidence
2. Assess care receiver's disability/medical condition severity
3. Evaluate functional limitations
4. Determine if constant care is required (20+ hours/week)
5. Calculate Treatment and Health Care Card eligibility
6. Document clinical reasoning
7. Provide recommendation to Delegate

**Assessment Criteria**:
- **Constant Care Definition**: Personal care and supervision totaling 20+ hours per week
- **Personal Care Includes**: Assistance with mobility, eating, bathing, toileting, dressing, medication management
- **Supervision Includes**: Monitoring for safety, preventing harm, managing behaviors

**Care Load Categories**:
- **High Care**: 35+ hours per week, intensive personal care
- **Standard Care**: 20-34 hours per week, regular personal care
- **Below Threshold**: <20 hours per week (ineligible)

**Business Rules**:
- Care must be provided in the home (not residential care)
- Care must be ongoing (permanent or at least 12 months)
- Multiple carers can combine hours if coordinated
- Respite care up to 63 days per year is allowed

**Outputs**:
- Care load determination (eligible/ineligible)
- Treatment and Health Care Card recommendation
- Clinical assessment report

---

### Step 7: Decision Gateway

**Duration**: 1 business day  
**Actor**: System (automated routing)

**Decision Logic**:
```
IF (Identity Verified = TRUE) AND
   (Residency = Eligible) AND
   (Care Load >= 20 hours/week) AND
   (Medical Evidence = Sufficient) AND
   (Income Test = Pass OR Asset Test = Pass) AND
   (No Exclusions)
THEN
   Route to: Approval Path (Step 8)
ELSE IF (Evidence Insufficient)
THEN
   Route to: Request More Information (Loop to Step 3 or 5)
ELSE
   Route to: Rejection Path (Step 8)
```

**Routing Outcomes**:
1. **Eligible**: All criteria met → Proceed to Delegate Decision (Approval)
2. **Ineligible**: One or more criteria failed → Proceed to Delegate Decision (Rejection)
3. **Insufficient Evidence**: Missing or unclear information → Request additional evidence (loop back)

**Business Rules**:
- System automatically routes based on assessment results
- Complex cases are flagged for senior delegate review
- Borderline cases require manual review
- All decisions must be reviewed by authorized delegate

---

### Step 8: Delegate Decision

**Duration**: 2-3 business days  
**Actor**: Delegate (Decision Maker)

**Activities**:
1. Review complete case file including:
   - Application details
   - Identity and residency verification
   - Medical evidence and assessment
   - Financial assessment results
   - Social work report (if applicable)
   - Care load assessment
2. Verify all legislative requirements are met
3. Make final determination (approve or reject)
4. Document decision reasoning with legislative references
5. Authorize payment commencement (if approved)
6. Sign off on decision

**Decision Criteria**:
- All eligibility criteria must be satisfied
- Evidence must be sufficient and credible
- Assessment must comply with legislation
- Decision must be defensible on review/appeal

**Approval Actions**:
- Authorize payment commencement
- Set payment start date (usually application date)
- Approve Treatment and Health Care Card (if eligible)
- Schedule next review date (usually 2 years)

**Rejection Actions**:
- Document specific reasons for rejection
- Identify which criteria were not met
- Provide legislative references
- Include review and appeal rights information

**Outputs**:
- Final decision (approved/rejected)
- Decision reasoning document
- Payment authorization (if approved)
- Review date (if approved)

---

### Step 9: Customer Notification

**Duration**: 2-3 business days  
**Actor**: System (automated), Service Officer (complex cases)

**Activities**:
1. Generate decision letter based on outcome
2. Include payment details (if approved) or rejection reasons (if rejected)
3. Explain payment rate and start date (if approved)
4. Provide review rights and appeal information
5. Include contact information for queries
6. Send via customer's preferred channel (mail, email, myGov)
7. Update customer record with notification date

**Approval Letter Contents**:
- Congratulations message
- Payment rate ($ per fortnight)
- Payment start date
- Payment method (direct deposit details)
- Treatment and Health Care Card details
- Obligations (reporting requirements)
- Next review date
- Contact information

**Rejection Letter Contents**:
- Clear explanation of decision
- Specific reasons for rejection
- Legislative references
- Review rights (13 weeks to request review)
- Appeal rights (if review unsuccessful)
- Alternative support options
- Contact information

**Business Rules**:
- Notification must be sent within 2 business days of decision
- Customer must receive written notification
- Review rights must be clearly explained
- Notification date starts review period clock

**Outputs**:
- Decision letter sent to customer
- Notification record in system
- Review rights period activated

---

### Step 10: Case Closure & Archiving

**Duration**: 1 business day  
**Actor**: System (automated), Service Officer (verification)

**Activities**:
1. Update customer record with final decision
2. Archive all supporting documents in document management system
3. Schedule next review date (if approved - typically 2 years)
4. Generate reporting metrics for case
5. Close case in workflow system
6. Trigger payment system (if approved)
7. Update statistical dashboards

**Archiving Requirements**:
- All documents must be retained for 7 years (regulatory requirement)
- Medical evidence stored in secure medical records system
- Financial evidence linked to taxation records
- Decision documents flagged for audit trail

**If Approved**:
- Payment commences on scheduled start date
- Customer added to ongoing payment monitoring
- Review scheduled for 2 years (or earlier if circumstances change)
- Treatment and Health Care Card issued

**If Rejected**:
- Case closed with rejection reason
- Customer can reapply if circumstances change
- Review period monitored (13 weeks)
- Alternative support options recorded

**Reporting Metrics Generated**:
- Processing time (application to decision)
- Decision outcome (approved/rejected)
- Evidence request count
- Social work intervention (yes/no)
- Delegate review time
- Customer satisfaction score (if survey completed)

**Outputs**:
- Closed case record
- Archived documentation
- Scheduled review (if approved)
- Performance metrics

---

## Business Rules Summary

### Eligibility Criteria

1. **Identity & Residency**:
   - Australian citizen or permanent resident
   - Living in Australia
   - Valid identity verification

2. **Care Requirements**:
   - Providing constant care (20+ hours per week)
   - Care is personal care and/or supervision
   - Care is provided in the home
   - Care is ongoing (permanent or 12+ months)

3. **Care Receiver Requirements**:
   - Has severe disability, medical condition, or is frail aged
   - Requires constant care due to condition
   - Not in residential care
   - Medical evidence supports care need

4. **Financial Requirements**:
   - Income below threshold ($336/fortnight single, $528/fortnight couple)
   - Assets below threshold (varies by homeowner status)
   - Not receiving incompatible payments

### Processing Rules

1. **Timeframes**:
   - Standard processing: 49 days maximum
   - Priority processing: 21 days (financial hardship)
   - Medical evidence: 21 days for doctor response
   - Review rights: 13 weeks from notification

2. **Evidence Requirements**:
   - Medical evidence must be <3 months old
   - Treating doctor must complete SA332 form
   - Financial evidence must be current
   - Identity documents must be certified

3. **Decision Authority**:
   - Service Officers: Applications up to $50,000 annual value
   - Delegates: All applications, mandatory for complex cases
   - Social Workers: Advisory only, no decision authority
   - Medical Assessment Team: Advisory only, no decision authority

### Exception Handling Rules

1. **Missing Evidence After 21 Days**:
   - Service Officer contacts customer directly
   - Extend deadline by 14 days if reasonable excuse
   - Reject application if no response after 35 days

2. **Complex Medical Condition**:
   - Escalate to senior Medical Assessment Team member
   - Request specialist medical opinion if needed
   - Extend processing time by 14 days if required

3. **Customer Dispute During Process**:
   - Place application on hold
   - Refer to complaints team
   - Resume processing after dispute resolved
   - Extend processing time by dispute duration

4. **Urgent Financial Hardship**:
   - Flag for priority processing (21-day target)
   - Consider crisis payment alongside main application
   - Fast-track medical evidence review
   - Expedite delegate decision

---

## Key Performance Indicators (KPIs)

### Processing Efficiency

1. **Processing Time**:
   - **Target**: 90% of applications processed within 49 days
   - **Measurement**: Days from application receipt to decision notification
   - **Current Performance**: 87% (needs improvement)

2. **First-Time Approval Rate**:
   - **Target**: 65%+ approved without additional evidence requests
   - **Measurement**: % of applications approved on initial evidence
   - **Current Performance**: 68% (meeting target)

3. **Social Work Intervention Rate**:
   - **Target**: 15-20% of applications (complex cases)
   - **Measurement**: % of applications requiring social work assessment
   - **Current Performance**: 18% (within target range)

### Quality Metrics

4. **Decision Accuracy**:
   - **Target**: 95%+ decisions upheld on review
   - **Measurement**: % of decisions not overturned on internal review
   - **Current Performance**: 94% (slightly below target)

5. **Evidence Completeness**:
   - **Target**: 80%+ applications with complete evidence on first submission
   - **Measurement**: % of applications not requiring additional evidence
   - **Current Performance**: 72% (needs improvement)

### Customer Experience

6. **Customer Satisfaction**:
   - **Target**: 7.5/10 or higher
   - **Measurement**: Post-decision survey score (1-10 scale)
   - **Current Performance**: 7.8/10 (exceeding target)

7. **Complaint Rate**:
   - **Target**: <5% of applications result in formal complaint
   - **Measurement**: % of applications with formal complaint lodged
   - **Current Performance**: 3.2% (meeting target)

### Operational Metrics

8. **Medical Evidence Response Time**:
   - **Target**: 80%+ medical reports received within 21 days
   - **Measurement**: % of medical reports received by deadline
   - **Current Performance**: 76% (needs improvement)

9. **Delegate Review Time**:
   - **Target**: Average 2 days for delegate decision
   - **Measurement**: Average days from case ready to delegate decision
   - **Current Performance**: 2.3 days (close to target)

---

## System Integrations

### Internal Systems

1. **Centrelink Master Customer Database**:
   - Customer identity verification
   - Existing payment records
   - Care receiver details
   - Income and asset information
   - Payment history

2. **Workflow Management System**:
   - Case tracking and routing
   - Task assignment
   - Deadline monitoring
   - Performance reporting
   - Audit trail

3. **Document Management System**:
   - Application documents
   - Medical evidence storage
   - Decision letters
   - Archived records
   - Secure document access

4. **Payment Delivery System**:
   - Payment authorization
   - Direct deposit processing
   - Payment scheduling
   - Payment history
   - Reconciliation

### External Systems

5. **Medicare Systems** (Read-Only):
   - Care receiver validation
   - Medical service history
   - Health Care Card eligibility
   - Provider verification

6. **myGov Portal**:
   - Online application submission
   - Document upload
   - Secure messaging
   - Notification delivery
   - Application status tracking

7. **Australian Taxation Office (ATO)**:
   - Income verification
   - Tax return data
   - Employment information
   - Investment income

8. **State/Territory Health Systems** (Limited):
   - Disability assessment results
   - Hospital discharge summaries
   - Specialist reports
   - Care coordination information

---

## Process Variations

### Priority Processing (Financial Hardship)

**Trigger**: Customer declares urgent financial hardship  
**Modified Timeline**: 21 days (instead of 49 days)  
**Changes**:
- Immediate assignment to senior Service Officer
- Fast-track medical evidence review (5 days)
- Expedited delegate decision (1 day)
- Consider interim crisis payment
- Daily progress monitoring

### Shared Care Arrangements

**Trigger**: Multiple carers for one care receiver  
**Additional Steps**:
- Identify all carers and their care hours
- Coordinate care schedules
- Allocate payment proportionally
- Document care coordination agreement
- Mandatory social work assessment

### Child Care Receiver (Under 16)

**Trigger**: Care receiver is a child under 16  
**Additional Requirements**:
- Child Disability Assessment Tool (instead of SA332)
- Pediatric specialist evidence
- School attendance and support documentation
- Family dynamics assessment
- Child protection clearance check

### Temporary Care Situations

**Trigger**: Care is temporary (e.g., post-surgery recovery)  
**Modified Assessment**:
- Minimum 12-month care period required
- Medical evidence must confirm duration
- Review scheduled at 6 months
- May approve for shorter period if meets criteria

---

## Risk Management

### Identified Risks

1. **Processing Delays**:
   - **Risk**: Applications not processed within 49 days
   - **Impact**: Customer financial hardship, SLA breach, complaints
   - **Mitigation**: Daily monitoring, priority flagging, resource allocation

2. **Incomplete Medical Evidence**:
   - **Risk**: Doctors not responding within 21 days
   - **Impact**: Processing delays, customer frustration
   - **Mitigation**: Early reminders, direct doctor contact, alternative evidence acceptance

3. **Fraud and Misrepresentation**:
   - **Risk**: False information on applications
   - **Impact**: Incorrect payments, financial loss, compliance issues
   - **Mitigation**: Identity verification, evidence validation, random audits, data matching

4. **Vulnerable Customer Harm**:
   - **Risk**: Customers in crisis not identified
   - **Impact**: Customer harm, reputational damage
   - **Mitigation**: Social work screening, risk flagging, support service referrals

5. **Decision Quality Issues**:
   - **Risk**: Incorrect eligibility decisions
   - **Impact**: Customer appeals, financial impact, compliance breaches
   - **Mitigation**: Delegate training, quality assurance reviews, decision templates

### Compliance Requirements

1. **Privacy and Confidentiality**:
   - All customer information must be handled according to Privacy Act 1988
   - Medical information requires specific consent
   - Information sharing limited to authorized purposes
   - Secure storage and transmission required

2. **Legislative Compliance**:
   - All decisions must comply with Social Security Act 1991
   - Processing must follow Social Security (Administration) Act 1999
   - Review rights must be provided per legislation
   - Audit trail required for all decisions

3. **Quality Assurance**:
   - 10% of decisions subject to quality review
   - Monthly performance reporting
   - Annual compliance audit
   - Continuous improvement program

---

## Continuous Improvement Opportunities

### Current Initiatives

1. **Digital Medical Evidence**:
   - Implement direct doctor-to-system medical report submission
   - Reduce 21-day evidence collection time to 14 days
   - Improve evidence completeness

2. **Automated Eligibility Screening**:
   - Use AI to pre-screen applications for obvious eligibility/ineligibility
   - Reduce Service Officer assessment time
   - Improve consistency

3. **Customer Self-Service**:
   - Enhanced myGov application with real-time validation
   - Reduce incomplete applications
   - Improve customer experience

4. **Predictive Analytics**:
   - Identify applications likely to require social work intervention
   - Proactive resource allocation
   - Reduce processing time

### Future Enhancements

1. **Integrated Care Assessment**:
   - Link with NDIS and aged care systems
   - Reduce duplicate assessments
   - Improve care coordination

2. **Real-Time Income Verification**:
   - Automatic income data from ATO
   - Reduce evidence requests
   - Improve accuracy

3. **Mobile Application**:
   - Mobile-friendly application process
   - Photo upload for documents
   - Push notifications for status updates

---

## Appendices

### Appendix A: Forms and Templates

- **SA332**: Carer Payment Medical Report
- **SA341**: Carer Payment Application Form
- **SA367**: Income and Assets Declaration
- **SA368**: Care Receiver Consent Form

### Appendix B: Legislation References

- Social Security Act 1991 - Part 2.19 (Carer Payment)
- Social Security (Administration) Act 1999 - Part 3 (Claims)
- Privacy Act 1988 - Australian Privacy Principles
- Disability Discrimination Act 1992

### Appendix C: Contact Information

- **Customer Service**: 1800 227 475
- **Complaints**: 1800 132 468
- **Interpreter Service**: 131 450
- **Website**: servicesaustralia.gov.au/carerpayment

### Appendix D: Glossary

- **Constant Care**: Personal care and supervision totaling 20+ hours per week
- **Delegate**: Authorized decision-maker under Social Security legislation
- **Care Receiver**: Person receiving care from the applicant
- **Treatment and Health Care Card**: Concession card for medical expenses
- **myGov**: Australian Government online services portal

---

**Document Control**

- **Version**: 1.0
- **Date**: May 2026
- **Author**: Services Australia - Business Process Team
- **Approved By**: Director, Carer Payment Division
- **Next Review**: May 2027
- **Classification**: Internal Use - Business Process Documentation

---

**End of Document**