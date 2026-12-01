## x) Reading Summary: Traficom Cybermeter User Guide

### 1. Summary and Checklist of the Assessment Process (p. 10)

Cybermeter provides a structured approach for assessing and improving an organisation's cybersecurity capabilities. Its assessment process has five steps:

- **Initiate assessment:** Management decides what will be assessed and appoints an assessment sponsor and facilitator.
- **Prepare for assessment:** Define the scope and critical dependencies, identify the necessary specialists, and agree on the assessment method and schedule.
- **Conduct assessment:** The facilitator and participating specialists evaluate existing cybersecurity practices using the Cybermeter self-assessment tool.
- **Identify development activities:** Analyse the results, set target maturity levels, and prioritise improvement measures.
- **Perform activities and update assessment:** Implement the improvements, update the assessment, and reassess when necessary.

**My observation:** Cybersecurity assessment should be a continuous process rather than a one-time checklist. Management support and cooperation between specialists are essential for turning findings into improvements.

### 2. Cybermeter Maturity Model (pp. 11–14)

Cybermeter evaluates how systematically an organisation manages cybersecurity. It uses four maturity indicator levels:

| Level | Description |
|---|---|
| **0** | Activities do not meet basic requirements. |
| **1** | Basic requirements are met, but practices may be informal and inconsistent. |
| **2** | Activities are more comprehensive, with documented processes, adequate resources, and clearly defined responsibilities. |
| **3** | Activities follow organisational policies, have monitored performance goals, and are continuously improved. |

The framework covers **11 cybersecurity domains**, including risk management, identity and access management, asset management, threat management, and incident response.

Each practice is assessed as:

- Not implemented
- Partly implemented
- Mostly implemented
- Completely implemented

For maturity calculations, *mostly implemented* and *completely implemented* count as implemented. All level-1 practices are required to reach level 1; progressing to levels 2 and 3 also requires fulfilling lower-level requirements and implementing more than half of the practices at the relevant higher level. A domain's maturity is determined by the **lowest maturity level of its objectives**.

**My observation:** Advanced security technology alone does not make an organisation mature. Strong basic practices, documented processes, clear ownership, and continuous improvement are equally important.

### 3. The Cybermeter Maturity Report (p. 23)

The Cybermeter maturity report is intended primarily for cybersecurity specialists, risk management professionals, and other technical stakeholders. It supports analysis, internal reporting, and planning improvements.

- It displays maturity levels **0–3** across all **11 cybersecurity domains**.
- It also presents maturity results for the objectives within each domain.
- It helps identify specific weaknesses and development opportunities.
- The Cybermeter model uses less strict scoring at levels 2 and 3 than the original C2M2 approach.

**My observation:** The report makes cybersecurity gaps easier to identify and discuss. Its real value is in helping an organisation prioritise improvements rather than simply obtaining a score.

### Conclusion

Cybermeter helps organisations assess cybersecurity in a structured and collaborative way. I learned that cybersecurity maturity depends on consistent practices, defined responsibilities, and regular reassessment. The results are most useful when they lead to concrete improvements.




## a) Make-Believe Analysis – Identity and Access Management

### Background

Northstar Software Ltd is a **fictional** Finnish software company that provides a customer-management platform to small businesses. The company employs permanent staff, contractors and IT administrators, and operates cloud services that require separate machine accounts.

Following a review of its onboarding and offboarding procedures, management asks a small team to discuss three practices under **ACCESS – 1. Establish and Maintain Identities** in Traficom's Kybermittari spreadsheet. The team must agree on implementation ratings based on what happens in practice—not merely what is written in policies.

### Participants

- **Maya, Cybersecurity Specialist:** Assesses access-control risks and credential protection.
- **Alex, Software Quality Engineer:** Evaluates whether workflows are consistent and testable.
- **Nina, HR Manager:** Explains how employee and contractor onboarding and departures work.
- **Leo, IT Operations Lead:** Manages user and service accounts and access provisioning.

### Assessment Meeting

**Maya:** “We have three related questions: Do people and services receive identities, do they receive credentials, and are identities removed when they are no longer needed? Let's discuss actual evidence for each one.”

**Nina:** “HR initiates onboarding and offboarding, but the IT team carries out the technical changes. We need to check where information could get lost between teams.”

**Alex:** “And let's distinguish between having a procedure and following it consistently. That matters for an honest maturity assessment.”

#### ACCESS-1a – Establishing identities

*Practice:* Identities are provisioned, at least in an ad hoc manner, for staff and other entities such as services or devices that need access to assets.

**Leo:** “Every new employee receives an individual account after an approved onboarding request. But older service accounts are not all in one inventory.”

**Alex:** “Our onboarding tests show employee accounts are created reliably. Service and automation identities are harder to trace, though.”

**Maya:** “Then the basic process operates in most cases, but we have gaps. I suggest **3 – Mostly implemented**.”

**Nina:** “Agreed. Let's make service-account ownership an explicit requirement.”

**Decision:** **3 – Mostly implemented.** **Improvement:** Leo will inventory service accounts and assign named owners.

#### ACCESS-1b – Issuing credentials

*Practice:* Credentials such as passwords, certificates and keys are issued for personnel and other identities needing access to assets.

**Maya:** “How are credentials issued once the account exists?”

**Leo:** “Staff receive individual credentials through our controlled onboarding workflow. We avoid shared staff passwords, and application credentials are issued through the IT process.”

**Alex:** “I checked recent onboarding records. Each account in our fictional sample had a recorded credential-issuance step.”

**Nina:** “HR also gives new employees instructions for setting their own passwords securely.”

**Maya:** “For the scope we assessed, the evidence supports **4 – Completely implemented**. We should still keep monitoring the process.”

**Decision:** **4 – Completely implemented.** **Improvement:** Maya will retain credential-issuance records.

#### ACCESS-1c – Removing identities

*Practice:* Identities are deprovisioned, at least in an ad hoc manner, when no longer required.

**Nina:** “Permanent employees are included in our departure checklist. Contractors are more difficult because their contracts can end without a timely HR notification.”

**Leo:** “That means some contractor accounts remain active until a manual account review catches them.”

**Alex:** “The offboarding process is not consistently effective. We have documented steps, but no reliable automated check that all account types were disabled.”

**Maya:** “An unnecessary active account is a security risk. This is **2 – Partly implemented**, not fully implemented.”

**Nina:** “I will coordinate contract-end notifications, and IT can automate account disabling.”

**Decision:** **2 – Partly implemented.** **Improvement:** Nina will coordinate automated offboarding and monthly account checks with IT.

### Agreed Assessment Results

| Subpoint | Practice | Implementation rating | Priority improvement |
|---|---|---|---|
| **ACCESS-1a** | Establish identities | **3 – Mostly implemented** | Inventory service identities and owners |
| **ACCESS-1b** | Issue credentials | **4 – Completely implemented** | Maintain issuance evidence |
| **ACCESS-1c** | Remove identities no longer needed | **2 – Partly implemented** | Automate contractor offboarding |

![Fictional ACCESS practice assessment and decisions](images/h6-Mature/h6-ACCESS-Assessment.png)

*Screenshot: The ACCESS domain in the Kybermittari workbook with the fictional responses, comments and improvement actions entered for practices 1a–1c. The remaining assessment practices were not evaluated in this exercise.*

### Discussion and Conclusion

**Alex:** “The ratings show why security maturity is not only about deploying tools. A procedure can exist and still have gaps when different teams must coordinate.”

**Nina:** “The offboarding issue is especially important to HR because contractors may leave without the same formal process as employees.”

**Leo:** “Our most useful next action is to connect HR departure notices to the identity system and review service accounts.”

**Maya:** “Exactly. The point of Cybermeter is to identify where real practices fall short and agree on measurable improvements.”



### b) Sucks or Succeeds – Evaluating Kybermittari

**When it could be useless:**

- **Inflated answers:** Staff rate practices as implemented without checking evidence, producing an unrealistic maturity assessment.
- **Limited participation:** Involving only IT can overlook business processes, HR responsibilities and operational risks.
- **No action afterwards:** Findings are recorded, but no one owns the improvements or follows up.
- **Chasing scores:** Management focuses on a high maturity rating rather than fixing real weaknesses.

For example, an organisation might claim that access management is effective even though former contractors still have active accounts.

**When it could be useful:**

- **Honest, evidence-based discussion:** Different departments agree on what is actually implemented.
- **Clear priorities:** Weak practices lead to specific improvement actions, owners and deadlines.
- **Management involvement:** Leaders provide the support and resources needed to act on findings.
- **Regular reassessment:** Comparing assessments over time helps track whether improvements work.

In our fictional Northstar Software Ltd assessment, HR, IT, cybersecurity and quality assurance identified delays in removing contractor access. The team could use this finding to improve offboarding and check progress in a later assessment.

**My reflection:** Kybermittari succeeds when it turns honest cross-functional assessment into practical improvements. It becomes a paperwork exercise when scores are treated as the final goal.

### c) Competition – Alternatives to Kybermittari

Two alternatives to Kybermittari are **NIST Cybersecurity Framework (CSF) 2.0** and the **Cybersecurity Capability Maturity Model (C2M2)**.

#### 1. NIST Cybersecurity Framework (CSF) 2.0

NIST CSF helps organisations identify and manage cybersecurity risks through six functions: **Govern, Identify, Protect, Detect, Respond, and Recover**.

- **Benefit:** Flexible and suitable for organisations of different sizes and sectors. It provides a common language for discussing cybersecurity risks.
- **Downside:** It does not provide Kybermittari's built-in, practice-by-practice maturity scoring; organisations must choose how to measure progress.

#### 2. Cybersecurity Capability Maturity Model (C2M2)

C2M2, developed by the US Department of Energy, assesses cybersecurity capabilities using maturity indicator levels **0–3** across different domains.

- **Benefit:** Provides detailed practices and a clear way to assess maturity and plan improvements.
- **Downside:** Completing a detailed assessment can require significant time and specialist input. Its background in the energy sector may make some guidance less immediately relevant to other organisations.

#### My reflection

I would choose **Kybermittari** for a Finnish organisation seeking a structured maturity assessment and locally relevant guidance. **NIST CSF 2.0** would be useful for high-level risk management discussions, while **C2M2** offers another detailed maturity-assessment approach. These are related frameworks: Kybermittari was developed using C2M2 and mappings to NIST CSF.





### Sources

- Traficom, [*Cybermeter User Guide*, Version 1.0, pp. 10–14, 23](https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf).
- Traficom, [*Kybermittari Assessment Tool v2.1*](https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx), ACCESS domain, “Establish and Maintain Identities”, practices 1a–1c.
- Fictional meeting scenario and practice ratings created for coursework; they do not represent a real company's assessment.
- [NIST – Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [US Department of Energy – C2M2](https://www.energy.gov/ceser/cybersecurity-capability-maturity-model-c2m2)









