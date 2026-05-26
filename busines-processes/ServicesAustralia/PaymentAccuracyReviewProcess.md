# Payment Accuracy Review (PAR) Process

## Process Overview

**Process ID:** `proc-servicesaustralia-001`  
**Business Context:** Services Australia  
**Process Type:** End-to-End Business Process  
**Estimated Duration:** 4-8 weeks  
**Complexity:** High

### Purpose
This process manages the complete Payment Accuracy Review (PAR) lifecycle from selection loading through interview, verification, suspension/restoration decisions, and final review completion. It ensures payment accuracy and customer eligibility compliance.

### Scope
- **Starts with:** PAR selection loaded to system
- **Ends with:** Review finalized and quality checked
- **Includes:** Interview scheduling, document verification, payment suspension/restoration, entitlement reassessment
- **Excludes:** Initial PAR selection process, debt recovery processes

---

## Process Diagram

```mermaid
flowchart TD
    Start([Start: PAR Selection Loaded])
    
    subgraph TeamLeader[PAR Team Leader]
        TL1[Distribute Selection Lists]
        TL2[Examine Records and Assign Review]
    end
    
    subgraph PARO[Payment Accuracy Reviews Officer]
        P1[Prepare for Interview]
        P2{Interview Type<br/>Decision}
        P3[Schedule Face-to-Face Interview]
        P4[Schedule Telephone Interview]
        P5[Initiate IDR]
        P6{Customer<br/>Attended?}
        P7[Conduct Interview]
        P8[Handle Failure to Attend]
        P9{Reschedule or<br/>Suspend?}
        P10[Request Verification from Customer]
        P11[Request Third Party Verification]
        P12[Wait for Customer Documents]
        P13[Wait for Third Party Response]
        P14{All Documents<br/>Received?}
        P15[Verify and Validate Information]
        P16[Contact Customer for Missing Documents]
        P17{Contact<br/>Successful?}
        P18[Check Vulnerabilities]
        P19{Vulnerabilities<br/>Found?}
        P20[Wait for Customer Contact]
        P21{Customer<br/>Contacted?}
        P22[Restore Payment]
        P23[Reassess Entitlement]
        P24{Changes<br/>Identified?}
        P25{Debt<br/>Identified?}
        P26[Finalize Review in IRS/RRRS]
    end
    
    subgraph System[System]
        S1[Send Review Initiation Letter]
        S2[Parallel Verification]
        S3[Join Verification]
        S4[Suspend Payment]
        S5[Cancel Payment]
        S6[Update Customer Record]
        S7[Record Debt]
    end
    
    subgraph Quality[Quality Development Officer]
        Q1[Refer to Social Worker]
        Q2[Quality Check]
    end
    
    End([End: Review Complete])
    
    Start --> TL1
    TL1 --> TL2
    TL2 --> P1
    P1 --> P2
    P2 -->|Face-to-Face| P3
    P2 -->|Telephone| P4
    P2 -->|IDR| P5
    P3 --> S1
    P4 --> S1
    P5 --> P10
    S1 --> P6
    P6 -->|Yes| P7
    P6 -->|No| P8
    P7 --> P10
    P8 --> P9
    P9 -->|Cannot Reschedule| P26
    P9 -->|Suspend| S4
    P10 --> S2
    S2 --> P11
    S2 --> P12
    P11 --> P13
    P12 --> S3
    P13 --> S3
    S3 --> P14
    P14 -->|Yes| P15
    P14 -->|No| P16
    P15 --> P23
    P16 --> P17
    P17 -->|Yes| P22
    P17 -->|No| P18
    P18 --> P19
    P19 -->|Yes| Q1
    P19 -->|No| S4
    Q1 --> P22
    S4 --> P20
    P20 --> P21
    P21 -->|Yes| P22
    P21 -->|No| S5
    P22 --> P23
    S5 --> P26
    P23 --> P24
    P24 -->|Yes| S6
    P24 -->|No| P26
    S6 --> P25
    P25 -->|Yes| S7
    P25 -->|No| P26
    S7 --> P26
    P26 --> Q2
    Q2 --> End
    
    style Start fill:#90EE90
    style End fill:#FFB6C1
    style P2 fill:#FFD700
    style P6 fill:#FFD700
    style P9 fill:#FFD700
    style P14 fill:#FFD700
    style P17 fill:#FFD700
    style P19 fill:#FFD700
    style P21 fill:#FFD700
    style P24 fill:#FFD700
    style P25 fill:#FFD700
    style S2 fill:#87CEEB
    style S3 fill:#87CEEB
```

---

## Process Steps

### Phase 1: Review Initiation and Assignment

#### 1. Distribute Selection Lists
- **Actor:** PAR Team Leader
- **Activity Type:** User Task
- **Description:** Team Leader receives PAR selections and distributes to team including CRN, payment types, and service centre locations
- **Output Data:**
  - [`PARReview`](../../business-objects/generated/ServicesAustralia/PARReview.json)

#### 2. Examine Records and Assign Review
- **Actor:** PAR Team Leader
- **Activity Type:** User Task
- **Description:** Initial examination to ensure reviews are suitable and assign to appropriate PARO
- **Business Rules:**
  - All reviews must be in interviewing officer's name before commencing
  - Reviews not to remain in positions
  - Identify reviews requiring transfer to other PAR teams

### Phase 2: Interview Preparation and Scheduling

#### 3. Prepare for Interview
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** PARO examines customer record, identifies verification needs, determines interview requirements
- **Input Data:**
  - [`PARReview`](../../business-objects/generated/ServicesAustralia/PARReview.json)
  - [`Customer`](../../business-objects/generated/ServicesAustralia/Customer.json)
- **Business Rules:**
  - Determine if partner interview required
  - Identify required modules/forms
  - Check for vulnerabilities or sensitivities

#### 4. Interview Type Decision
- **Actor:** PARO
- **Decision Type:** Exclusive Gateway
- **Description:** Determine appropriate interview method based on customer circumstances
- **Conditions:**
  - **Face-to-Face:** Standard approach for most customers
  - **Telephone:** When customer cannot attend in person
  - **IDR:** When customer circumstances meet specific criteria for Intensive Desktop Review

#### 5-7. Schedule Interview / Initiate IDR
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Arrange interview or initiate IDR based on decision
- **Output Data:**
  - [`Interview`](../../business-objects/generated/ServicesAustralia/Interview.json)

#### 8. Send Review Initiation Letter
- **Actor:** System
- **Activity Type:** Service Task
- **Description:** System sends letter to customer with interview details and document requirements
- **Business Rules:**
  - Letter issued under section 63 of Social Security (Administration) Act 1999
  - Include list of required verification documents
  - Warn of suspension/cancellation consequences

### Phase 3: Interview Conduct

#### 9. Customer Attended Decision
- **Actor:** System
- **Decision Type:** Exclusive Gateway
- **Description:** Determine if customer attended scheduled interview
- **Conditions:**
  - **Yes:** Proceed with interview
  - **No:** Handle failure to attend

#### 10. Conduct Interview
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** PARO conducts interview, gathers information, completes modules, identifies verification needs
- **Input Data:**
  - [`Interview`](../../business-objects/generated/ServicesAustralia/Interview.json)
  - [`Customer`](../../business-objects/generated/ServicesAustralia/Customer.json)
- **Output Data:**
  - Updated [`Interview`](../../business-objects/generated/ServicesAustralia/Interview.json)
  - [`VerificationRequest`](../../business-objects/generated/ServicesAustralia/VerificationRequest.json) (list)

#### 11-12. Handle Failure to Attend
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Contact customer, attempt to reschedule or consider suspension
- **Business Rules:**
  - Make genuine attempts to contact customer
  - Check for vulnerabilities before suspension
  - Document all contact attempts

### Phase 4: Verification Process

#### 13. Request Verification from Customer
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Issue RFI letter requesting required verification documents
- **Output Data:**
  - [`VerificationRequest`](../../business-objects/generated/ServicesAustralia/VerificationRequest.json)
- **Business Rules:**
  - Customer has 23 days to respond
  - Can upload documents via myGov or Express Plus app
  - Must attach copy of letter with documents

#### 14-17. Parallel Verification (Customer and Third Party)
- **Actor:** PARO, Third Party
- **Activity Type:** Parallel Gateway
- **Description:** Simultaneously request verification from customer and third parties
- **Business Rules:**
  - Third party requests use QSS40 form
  - Third party has 28 days to respond
  - Contact third party by phone before sending request
  - Third parties obligated under section 192 of Social Security (Administration) Act 1999

#### 18. All Documents Received Decision
- **Actor:** PARO
- **Decision Type:** Exclusive Gateway
- **Description:** Determine if all requested documents have been received
- **Conditions:**
  - **Yes:** Proceed to verification
  - **No:** Contact customer for missing documents

#### 19. Verify and Validate Information
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** PARO verifies all information provided meets requirements
- **Input Data:**
  - [`VerificationRequest`](../../business-objects/generated/ServicesAustralia/VerificationRequest.json)
  - [`Document`](../../business-objects/generated/ServicesAustralia/Document.json) (list)
- **Business Rules:**
  - Verify within scope period
  - Update record if voluntary information provided outside scope
  - Continue verification even if payment cancelled

### Phase 5: Suspension and Restoration

#### 20-22. Contact Customer for Missing Documents
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Attempt to contact customer about missing documents
- **Business Rules:**
  - Make genuine attempts to contact
  - Follow agency phone contact requirements
  - Extend response date if customer needs more time

#### 23-24. Check Vulnerabilities
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Check for customer vulnerabilities or sensitivities before suspension
- **Business Rules:**
  - Check comprehensive list of vulnerability screens
  - Consider address history changes
  - Seek guidance from Quality Development Officer if unsure

#### 25. Refer to Social Worker
- **Actor:** Quality Development Officer
- **Activity Type:** User Task
- **Description:** Refer customer to social worker for support with vulnerabilities
- **Business Rules:**
  - Social worker helps support customer with vulnerabilities
  - May prevent suspension being applied

#### 26. Suspend Payment
- **Actor:** System
- **Activity Type:** Service Task
- **Description:** System suspends payment with 14-day hold period
- **Output Data:**
  - [`PaymentSuspension`](../../business-objects/generated/ServicesAustralia/PaymentSuspension.json)
- **Business Rules:**
  - Suspension reason code required
  - Date of effect determined by payment type
  - Display on Access (DOA) DOC created
  - 14-day hold period for customer contact

#### 27-29. Customer Contact After Suspension
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Handle customer contact after suspension
- **Business Rules:**
  - Close DOA DOC after customer responds
  - Re-establish ongoing eligibility before restoration
  - Cannot restore if >13 weeks after cancellation notification

#### 30. Restore Payment
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Restore payment after customer provides required information
- **Business Rules:**
  - Update circumstances before restoration to avoid incorrect arrears
  - Follow payment-specific restoration procedures

#### 31. Cancel Payment
- **Actor:** System
- **Activity Type:** Service Task
- **Description:** Cancel payment after 14 days with no customer contact
- **Business Rules:**
  - Make genuine attempts to contact before cancellation
  - Check for vulnerabilities or sensitivities
  - Document all attempts

### Phase 6: Reassessment and Finalization

#### 32. Reassess Entitlement
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** Reassess customer's payment entitlement based on verified information
- **Input Data:**
  - [`Customer`](../../business-objects/generated/ServicesAustralia/Customer.json)
  - [`VerificationRequest`](../../business-objects/generated/ServicesAustralia/VerificationRequest.json)
  - [`Document`](../../business-objects/generated/ServicesAustralia/Document.json) (list)

#### 33. Changes Identified Decision
- **Actor:** PARO
- **Decision Type:** Exclusive Gateway
- **Description:** Determine if changes to customer circumstances were identified
- **Conditions:**
  - **Yes:** Update customer record
  - **No:** Proceed to finalization

#### 34. Update Customer Record
- **Actor:** System
- **Activity Type:** Service Task
- **Description:** System updates customer record with verified information
- **Business Rules:**
  - Select review from screen before updating (within review image)
  - Updates captured for attribution purposes

#### 35. Debt Identified Decision
- **Actor:** PARO
- **Decision Type:** Exclusive Gateway
- **Description:** Determine if a debt was identified during review
- **Conditions:**
  - **Yes:** Record debt
  - **No:** Proceed to finalization

#### 36. Record Debt
- **Actor:** System
- **Activity Type:** Service Task
- **Description:** System records debt in RRRS and initiates debt recovery
- **Output Data:**
  - Debt record in RRRS
- **Business Rules:**
  - Separate DOC required for all debts
  - Debt amount and period recorded

#### 37. Finalize Review in IRS/RRRS
- **Actor:** PARO
- **Activity Type:** User Task
- **Description:** PARO finalizes review, records outcome, completes documentation
- **Output Data:**
  - [`ReviewOutcome`](../../business-objects/generated/ServicesAustralia/ReviewOutcome.json)
- **Business Rules:**
  - Record all significant decisions in PAR DOC
  - Separate DOC for suspensions, cancellations, debts
  - Check for outstanding DOCs or annotations before finalization

#### 38. Quality Check
- **Actor:** Quality Development Officer
- **Activity Type:** User Task
- **Description:** Quality officer reviews outcome for accuracy and completeness
- **Business Rules:**
  - Verify all required actions completed
  - Confirm documentation is complete
  - Validate outcome accuracy

---

## Business Objects

This process uses the following business objects:

| Business Object | Usage | Key Activities |
|----------------|-------|----------------|
| [`PARReview`](../../business-objects/generated/ServicesAustralia/PARReview.json) | Input/Output | All activities - main process object |
| [`Customer`](../../business-objects/generated/ServicesAustralia/Customer.json) | Input | Prepare for Interview, Conduct Interview, Reassess Entitlement |
| [`Interview`](../../business-objects/generated/ServicesAustralia/Interview.json) | Output | Schedule Interview, Conduct Interview |
| [`VerificationRequest`](../../business-objects/generated/ServicesAustralia/VerificationRequest.json) | Output | Request Verification, Verify Information |
| [`Document`](../../business-objects/generated/ServicesAustralia/Document.json) | Input | Verify and Validate Information |
| [`PaymentSuspension`](../../business-objects/generated/ServicesAustralia/PaymentSuspension.json) | Output | Suspend Payment, Restore Payment |
| [`ReviewOutcome`](../../business-objects/generated/ServicesAustralia/ReviewOutcome.json) | Output | Finalize Review |

---

## Business Rules

### Validation Rules
1. **Review Assignment:** All reviews must be in interviewing officer's name before commencing action
2. **Interview Timeframe:** Customer has 14 days from interview date to provide requested information
3. **Document Response Time:** Customer has 23 days to respond to RFI letter
4. **Third Party Response Time:** Third parties have 28 days to respond to QSS40 request
5. **Remote Area Allowance:** Add 7 calendar days for customers in remote areas

### Decision Rules
1. **Interview Type Selection:**
   - Face-to-face: Standard approach for most customers
   - Telephone: When customer cannot attend in person
   - IDR: When customer circumstances meet specific criteria

2. **Suspension Criteria:**
   - Failed to provide requested information
   - Failed to attend interview without valid reason
   - No vulnerabilities or sensitivities preventing suspension

3. **Restoration Eligibility:**
   - Customer provides required information
   - Within 13 weeks of suspension/cancellation notification
   - Ongoing eligibility re-established

### Compliance Rules
1. **Legislative Authority:**
   - Section 63: Requirement to attend Department
   - Section 192: General power to obtain information
   - Section 195: Obtaining information to verify claims

2. **Vulnerability Checks:**
   - Must check for vulnerabilities before suspension
   - Social worker referral may be required
   - Consider customer circumstances and sensitivities

3. **Documentation Requirements:**
   - Record all significant decisions in PAR DOC
   - Separate DOC for suspensions, cancellations, debts
   - Document all contact attempts and outcomes

---

## Integration Points

| Integration | Type | Activity | Description |
|------------|------|----------|-------------|
| Integrated Review System (IRS) | System | Multiple | Review workflow management and tracking |
| Random Review Results System (RRRS) | System | Finalize Review | Record review outcomes and debts |
| myGov | Portal | Document Submission | Customer document upload |
| Express Plus App | Mobile | Document Submission | Customer document upload via mobile |
| Services Australia Secure Mail | Email | Third Party Requests | Secure email to third parties |

---

## Exception Handling

### Error Scenarios

1. **Customer Fails to Attend Interview**
   - **Trigger:** Customer does not attend scheduled interview
   - **Handling:** Contact customer, attempt to reschedule
   - **Recovery:** Reschedule or suspend payment if no valid reason

2. **Incomplete Documentation**
   - **Trigger:** Customer provides incomplete documents
   - **Handling:** Contact customer for missing documents
   - **Recovery:** Extend timeframe or suspend if no response

3. **Third Party Non-Response**
   - **Trigger:** Third party does not respond within 28 days
   - **Handling:** Follow up contact, send second request if needed
   - **Recovery:** Proceed with available information or suspend

4. **Payment Suspension Required**
   - **Trigger:** Customer fails to provide information
   - **Handling:** Check vulnerabilities, suspend payment
   - **Recovery:** Restore when customer provides information

5. **Customer Vulnerability Identified**
   - **Trigger:** Vulnerability or sensitivity identified
   - **Handling:** Refer to social worker, provide support
   - **Recovery:** Work with customer to complete review

---

## Performance Metrics

### Key Performance Indicators
- **Average Review Duration:** Target 4-8 weeks from initiation to completion
- **Interview Attendance Rate:** Percentage of customers attending scheduled interviews
- **Document Response Rate:** Percentage of customers providing requested documents within timeframe
- **Suspension Rate:** Percentage of reviews requiring payment suspension
- **Restoration Rate:** Percentage of suspended payments successfully restored
- **Debt Identification Rate:** Percentage of reviews identifying overpayments

### Service Level Agreements
- **Initial Contact:** Within 2 business days of review assignment
- **Interview Scheduling:** Within 5 business days of preparation completion
- **Verification Request:** Within 2 business days of interview completion
- **Suspension Decision:** Within 23 days of verification request (customer) or 28 days (third party)
- **Review Finalization:** Within 5 business days of all verification received

---

## Process Metadata

```json
{
  "processId": "proc-servicesaustralia-001",
  "processName": "Payment Accuracy Review (PAR) Process",
  "version": "1.0.0",
  "context": "ServicesAustralia",
  "complexity": "high",
  "estimatedDuration": "4-8 weeks",
  "documentReference": "FOI/LEX 82995",
  "generatedFrom": "business-blueprints/payment_accuracy_reviews_par.md",
  "generatedDate": "2026-05-25T03:00:00Z",
  "bpmnFile": "business-processes/ServicesAustralia/PaymentAccuracyReviewProcess.bpmn"
}
```

---

**Generated by:** BAW Blueprint Parser Mode  
**Source Document:** Business_Blueprint_Lab/payment_accuracy_reviews_par.md  
**Last Updated:** 2026-05-25T03:00:00Z  
**Version:** 1.0.0