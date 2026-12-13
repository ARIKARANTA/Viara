# VIARA × Verona --- Academic Credential Verification

> **Integration brief for the Verona engineering team**\
> **Academic data source:** SIA Universitas Mataram (SIA UNRAM)\
> **Target website:** https://sia.unram.ac.id/\
> **Status:** Integration proposal and demo preparation

## TL;DR

VIARA is an AI-powered career guidance and opportunity-matching platform
for students and early-career users. We want to explore using **Verona**
to verify selected academic claims from a student's authenticated SIA
UNRAM session. These trusted claims could support scholarship and
opportunity matching without VIARA unnecessarily collecting or storing
raw academic records.

For the first proof of concept, we propose checking:

1.  **Active student status** at Universitas Mataram.
2.  **GPA/IPK threshold**, for example whether GPA is at least 3.50, if
    the information is available and can be verified through the
    supported flow.

We are preparing a VIARA web scaffold and an authorized student test
account. We would appreciate Verona's guidance on the integration setup,
authenticated-session flow, proof/result format, and backend validation.

## 1. What VIARA Does

VIARA is intended to help university students and early-career users
understand their career readiness and discover relevant opportunities,
including scholarships, internships, and early-career pathways.

Its broader direction includes: - AI-assisted career guidance and
mentoring. - Matching students with scholarships and opportunities. -
Mapping academic and competency information to opportunity
requirements. - Using verified claims, where appropriate, to improve the
reliability of eligibility checks.

Some opportunities require evidence of current student status, minimum
GPA, study program, or academic progress. VIARA wants to explore whether
a student can prove selected claims from an official university
information system rather than relying only on manually entered
information.

Our intended privacy principle is **data minimization**: request and use
only the claim needed for a particular purpose. The exact information
disclosed, proof mechanism, and retention design must be agreed during
integration.

## 2. Target Website and Data Source

**SIA Universitas Mataram (SIA UNRAM):** https://sia.unram.ac.id/

The intended source is the student-facing SIA UNRAM website after a
student has authenticated.

### Pages to inspect, if available

-   Student dashboard or academic summary.
-   Student profile / identity information.
-   Student status or study-progress information.
-   GPA/IPK summary.
-   Transcript or course-grade information, if needed for a later phase.

The actual page paths, labels, and available fields will be confirmed by
inspecting the authorized test account. We are not assuming every item
listed above is available or accessible to an automated verification
flow.

## 3. Initial Verification Scope

We propose a small first demo rather than attempting to verify an entire
academic record.

  -----------------------------------------------------------------------
  Priority                Candidate claim         Intended check
  ----------------------- ----------------------- -----------------------
  Initial                 Active student status   Determine whether the
                                                  student is currently
                                                  registered as active at
                                                  Universitas Mataram.

  Initial / optional      GPA/IPK threshold       Determine whether GPA
                                                  meets an agreed
                                                  threshold,
                                                  e.g. `GPA >= 3.50`, if
                                                  supported.

  Later / optional        Faculty and study       Verify the student's
                          program                 faculty or study
                                                  program, if relevant
                                                  and available.

  Later / optional        Semester and            Verify selected
                          accumulated credits     academic-progress
                          (SKS)                   attributes, if relevant
                                                  and available.

  Later / optional        Graduation status       Verify graduation
                                                  status, if relevant and
                                                  available.
  -----------------------------------------------------------------------

**These are candidate attributes, not confirmed SIA fields or confirmed
Verona capabilities.** The exact first-demo claims will be finalized
after page inspection and discussion with Verona.

## 4. Proposed User Journey

The diagram describes the intended user experience. It is a proposal for
discussion, not a statement that every step is already implemented.

``` mermaid
flowchart TD
    A["Student opens VIARA"] --> B["Selects Academic Verification"]
    B --> C["Chooses a claim to verify"]
    C --> D["VIARA prepares verification request"]
    D --> E["Verona verification flow is initiated"]
    E --> F["Student authenticates to SIA UNRAM"]
    F --> G["Selected academic information is checked"]
    G --> H["Verona returns verification result / proof"]
    H --> I["VIARA backend validates the result"]
    I --> J{"Result valid?"}
    J -->|Yes| K["VIARA displays verified claim"]
    J -->|No / unavailable| L["VIARA displays not verified or unable to verify"]
```

### Expected user experience

1.  The student signs in to VIARA.
2.  The student selects an academic verification action.
3.  VIARA explains which claim is requested and why.
4.  The student proceeds through the verification journey supported by
    Verona.
5.  The student authenticates to SIA UNRAM, if required by the agreed
    flow.
6.  The selected claim is checked.
7.  VIARA receives the result and validates it using the agreed backend
    process.
8.  VIARA displays **Verified**, **Not verified**, or **Unable to
    verify**.

The exact interaction between Verona and the authenticated SIA
session---including browser/session control, consent, and result
delivery---needs to be confirmed with Verona.

## 5. Proposed Technical Architecture

``` mermaid
flowchart LR
    U["Student"] --> UI["VIARA Web App"]
    UI --> API["VIARA Backend"]
    API --> V["Verona Integration"]
    V <--> SIA["SIA UNRAM"]
    V --> P["Verification result / proof"]
    P --> API
    API --> VAL["Backend validation"]
    VAL --> UI
    UI --> OUT["Verified claim shown to student"]
```

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Student                             Initiates verification, provides
                                      consent, and authenticates to SIA
                                      UNRAM through the agreed process.

  VIARA frontend                      Presents the request and displays
                                      the final status.

  VIARA backend                       Coordinates the request, handles
                                      server-side integration, validates
                                      the returned result according to
                                      Verona's guidance, and stores only
                                      the necessary outcome/reference.

  Verona                              Provides the supported verification
                                      integration and proof/result
                                      mechanism. Exact capabilities to be
                                      confirmed.

  SIA UNRAM                           Source website for academic
                                      information, subject to university
                                      access rules and technical
                                      feasibility.
  -----------------------------------------------------------------------

We expect the backend to be the trusted point for validating the result.
A frontend callback or client-side display value alone should not be
treated as sufficient evidence of verification.

## 6. Current Preparation and Demo Readiness

### VIARA team

-   [ ] Prepare a minimal VIARA web scaffold with an **Academic
    Verification** entry point.
-   [ ] Inspect relevant SIA UNRAM pages using an authorized student
    account.
-   [ ] Select one or two initial claims for the demo.
-   [ ] Prepare test scenarios and expected outcomes.
-   [ ] Integrate the Verona SDK/API following the instructions provided
    by Verona.

### Guidance requested from Verona

-   [ ] Review the use case and confirm whether the SIA UNRAM login flow
    is technically suitable.
-   [ ] Share recommended SDK/API integration steps and configuration.
-   [ ] Explain the supported authentication, session, and consent flow.
-   [ ] Confirm what result or proof is returned to VIARA.
-   [ ] Explain how the VIARA backend should validate the result.
-   [ ] Support a test of the agreed initial claim(s), if feasible.

**Implementation status:** This document describes the intended
integration and preparation work. It does not claim that the Verona
integration or end-to-end verification has already been implemented or
tested.

### Demo materials

-   SIA UNRAM: https://sia.unram.ac.id/
-   VIARA repository: **\[Add GitHub repository URL when available\]**
-   VIARA demo / preview: **\[Add preview URL when available\]**
-   Short demo recording: **\[Add link when available\]**

Replace the placeholders above with real links before sharing this
brief.

## 7. Questions for Verona Engineers

1.  **Authenticated websites:** Can Verona support a verification flow
    where the source website requires a student to log in?
2.  **User session:** What is the recommended way for the student to
    authenticate and maintain control of their session?
3.  **Consent:** How should VIARA explain the requested claims and
    capture the student's consent?
4.  **Claim-level verification:** Can Verona verify an individual
    attribute or threshold (e.g. active student status or `GPA >= 3.50`)
    without disclosing the full academic record?
5.  **Proof/result format:** What does Verona return to the integrating
    application---an extracted value, a proof, a verification status, or
    a combination?
6.  **Backend validation:** What must the VIARA backend do to validate
    the returned proof/result?
7.  **Integration setup:** Which SDK, API, configuration, callback, or
    environment variables should we prepare?
8.  **Testing:** What is the recommended way to run an initial test
    against SIA UNRAM, and what information do you need from our side?

## 8. Proposed First Test

1.  Confirm the SIA UNRAM URL and inspect relevant pages using an
    authorized student test account.
2.  Agree on one initial claim---preferably active student status, if
    clearly displayed.
3.  Prepare the minimal VIARA scaffold and integrate the Verona flow
    according to Verona's instructions.
4.  Run the flow with the student operating the authorized test account.
5.  Check whether the intended claim can be obtained and whether the
    returned result/proof can be validated by the VIARA backend.
6.  If the first claim works, consider a GPA-threshold test.
7.  Record limitations, required changes, and next steps.

## 9. Privacy and Test Account Handling

-   Use a dedicated, authorized test account whenever possible.
-   Do not put usernames, passwords, session cookies, tokens, or other
    credentials in this document, a public repository, frontend source
    code, or issue tracker.
-   Do not send student passwords to Verona. Coordinate any required
    test access through a secure, approved process and keep
    authentication under the student's control.
-   Use real student data only with appropriate institutional
    authorization and student consent.
-   Minimize the information processed and retained. Avoid storing full
    transcripts or unrelated academic details when a limited claim is
    sufficient.
-   Agree with the university and Verona on applicable data-handling,
    security, and retention requirements before production deployment.

## 10. Expected Meeting Outcomes

By the end of the meeting, we would like to establish:

-   Whether the authenticated SIA UNRAM flow is feasible with Verona.
-   Which academic claims can realistically be tested first.
-   The required VIARA scaffold, SDK/API setup, and configuration.
-   The expected result/proof format and backend validation procedure.
-   The secure process for conducting the first test.
-   Responsibilities and next steps for both teams.

------------------------------------------------------------------------

## Contact and Project Links

  Item              Link / detail
  ----------------- -----------------------------------------
  Project           VIARA
  Academic source   https://sia.unram.ac.id/
  Repository        Add link when available
  Demo preview      Add link when available
  Project contact   Add team contact details before sharing

> **Scope note:** This is an integration brief for technical discovery.
> Verona's support for SIA UNRAM, access to authenticated pages,
> availability of specific academic attributes, and the exact proof
> mechanism are all items to validate with the Verona engineering team.
> Do not include credentials or private student records in this
> document.
