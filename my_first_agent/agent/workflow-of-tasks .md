# Workflow of Tasks

*Replace all bracketed prompts with information specific to your proposed system. Delete instructional text that does not belong in your final specification. Add or remove task sections as needed. Every task shown in the general workflow must have a corresponding task specification below.*

## 1. Workflow Overview
### 1.1 Workflow Goal
This workflow supports the system goal defined in `my_first_agent/README.md`.

### 1.2 Workflow Trigger

A student will submit a registration for the CPVC Hackathon

### 1.3 Completion Condition at Runtime

    # The workflow is complete when the student's valid registration has been recorded in the Hackathon attendance list and the student has received a registration confirmation. If the registration cannot be processed automatically, the workflow is complete when the system updates student's attendance staus or likelihood of attending in the attendance planning list
The workflow is complete when the student's registration has been recorded, their attendance status or estimated likelihood has been determines, and the attendance estimate has been updated. If the case requires organizer review, the workflow is complete after the organizer provides a decision and the attendance estimate is updated. 

### 1.4 General Workflow

    # When a student submits the CPVC Hackathon registration form, the form will collect the student's basic registration information and check that all required fields are complete and valid. As the event approaches, the system sends one purposeful attendance confirmation message asking students whether they still plan to attend. If the student confirms attendance, the system will mark them as confirmed and update automatically the estimated attendance total. If student indicates they cannot attend, the system makes them as not attending and removes them from expected attendance total. If the student does not respond, the system keeps their status as no repsonse and uses the club's historical attendance rate to estimate whether they will attend. CPVC organizers can review unclear or unusual responses before final food, drink, and swag quantities are planned. 
When a student submits the CPVC Hackathon Registration form, the system checks that the required information is complete and valid, then records the registration. As the event approaches, the system sends an attendance confirmation request asking whether the student still plans to attend. If the student confirms attendance, the system marks them as confirmed. If the student does not respond by the deadline, the system applied the club's historical attendance rate to estimate their likelihood of attneding.
If a response is unclear or the historical estimate needs review, a CPVC organizer reviews the case and provides a decision. The system then updates the attendance estimate to help organizers plan food, drinks, and swag.


### 1.5 Workflow Diagram

```mermaid
flowchart TD
    A["Student submits Hackathon registration"] --> D0{"D0: Is the registration complete and valid?"}

    D0 -->|Yes| T1["T1: Record registration"]
    D0 -->|No| T7["T7: Review registration"]

    T1 --> T2["T2: Send confirmation request"]
    T2 --> D1{"D1: Did the student respond by the deadline?"}

    D1 -->|Yes| D2{"D2: What was the response?"}
    D2 -->|Will attend| T3["T3: Mark confirmed attendance"]
    D2 -->|Cannot attend| T4["T4: Mark unlikely attendance"]
    D2 -->|Unclear| T7

    D1 -->|No| T5["T5: Apply historical attendance estimate"]
    T5 --> D3{"D3: Is organizer review needed?"}
    D3 -->|Yes| T7
    D3 -->|No| T6["T6: Update attendance estimate"]

    T7 -->|Registration corrected| T1
    T7 -->|Attendance case resolved| T6

    T3 --> T6
    T4 --> T6
    T6 --> C1(["C1: Attendance estimate updated"])
```
