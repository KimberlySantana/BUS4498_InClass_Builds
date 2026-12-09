# Review registration Task Specification

## Basic Information

- **Task ID:** T7
- **Task name:** Review registration
- **Task type:** Decide
- **Task owner:** CPVC Event Planning Lead or designated organizer

## 1. Task Description

Review registrations and attendance cases that the system cannot process automatically. The organizer examines the available information, determines how to resolve the issue, and records a decision.

For an incomplete or invalid registration, the organizer determines whether it can be corrected and returned to T1. For an unclear response or unresolved attendance estimate, the organizer determines the appropriate attendance status or approved numeric likelihood for T6. The organizer may leave a case unresolved if there is not enough information to make a decision.

## 2. Inputs

### Input 1

- **Input name:** Review case
- **Contents and format:** A case record containing the registration identifier if available, the reason for review, relevant registration or attendance information, and any known error or uncertain action status.
- **Source:** Registration validation; D2: What was the response?; T5: Apply historical attendance estimate; or an exception from T1, T2, T3, T4, or T6.

### Input 2

- **Input name:** Supporting information
- **Contents and format:** Available information needed for the specific case, such as the registration record, student response, approved historical attendance information, or the status of a failed system action.
- **Source:** The task or system record that sent the case for review.

- **If a required input is missing or invalid:** The organizer records what is missing and keeps the case unresolved until the information can be obtained. The case is not treated as approved or complete.

## 3. Outputs

### Output 1

- **Output name:** Corrected registration
- **Contents and format:** A corrected registration containing the required information and the organizer's review decision.
- **Next task or recipient:** T1: Record registration.
- **Complete when:** The organizer has supplied the required corrections and the registration is ready to be recorded.

### Output 2

- **Output name:** Organizer attendance decision
- **Contents and format:** A decision containing the registration identifier, approved attendance status or numeric likelihood, decision date, and any relevant notes.
- **Next task or recipient:** T6: Update attendance estimate.
- **Complete when:** The organizer has recorded a supported decision that T6 can use.

### Output 3

- **Output name:** Unresolved review case
- **Contents and format:** A case record containing the unresolved issue, missing information or uncertain action outcome, and the next action needed.
- **Next task or recipient:** CPVC Event Planning Lead, or another designated CPVC organizer if the lead performed the initial review.
- **Complete when:** The unresolved issue and responsible recipient are documented. The attendance workflow remains incomplete until the issue is resolved.

## 4. Planned Tools

### Tool 1

- **Tool name:** Not applicable — manual task.
- **Input:** Review case; Supporting information.
- **Output:** Corrected registration, Organizer attendance decision, or Unresolved review case.
- **Implementation Route:** Not applicable — manual task.
- **Integration approach:** Not applicable — manual task.
- **Role in this task:** The organizer reviews the case and records a decision or identifies the information needed to resolve it.
- **Task timeout:** Human response deadline: one business day after the case is assigned.
- **Maximum retries:** Not applicable — manual task.
- **Retry only when:** Not applicable — manual task.
- **On timeout, exhausted retries, or an error that cannot be retried:** If the deadline is missed, send the unresolved case to the CPVC Event Planning Lead, or another designated organizer if the lead is the reviewer. A missed deadline does not count as approval.
