# Mark confirmed attendance Task Specification

## Basic Information

- **Task ID:** T3
- **Task name:** Mark confirmed attendance
- **Task type:** Act
- **Task owner:** System

## 1. Task Description

Update a student's attendance status to confirmed when the student responds that they plan to attend the CPVC Hackathon. This status allows the workflow to include the student in the attendance estimate.

## 2. Inputs

### Input 1

- **Input name:** Attendance confirmation response
- **Contents and format:** A structured response containing the registration identifier and the student's answer indicating that they plan to attend.
- **Source:** D2: What was the response?

### Input 2

- **Input name:** Recorded registration
- **Contents and format:** A structured registration record containing the registration identifier and current attendance status.
- **Source:** T1: Record registration.

- **If a required input is missing or invalid:** Do not update the attendance status. Document the problem and send the case to T7: Review registration.

## 3. Outputs

### Output 1

- **Output name:** Confirmed attendance status
- **Contents and format:** An updated registration record containing the registration identifier, attendance status of confirmed, and the time the status was updated.
- **Next task or recipient:** T6: Update attendance estimate.
- **Complete when:** The confirmed status is saved and available for T6 to use.

### Output 2

- **Output name:** Attendance status exception
- **Contents and format:** A record containing the registration identifier if available, the problem encountered, and the update status if known.
- **Next task or recipient:** T7: Review registration.
- **Complete when:** The issue is documented and available to the CPVC organizer for review.

## 4. Planned Tools

### Tool 1

- **Tool name:** `mark_confirmed_attendance`
- **Input:** Attendance confirmation response; Recorded registration.
- **Output:** Confirmed attendance status or Attendance status exception.
- **Implementation Route:** Database queries.
- **Integration approach:** Direct integration.
- **Role in this task:** Match the student's confirmation response to their registration record and update the attendance status to confirmed.
- **Task timeout:** 30 seconds per task run.
- **Maximum retries:** 1
- **Retry only when:** A temporary database error occurs and the system confirms that the update was not applied. Check the current status before retrying to avoid duplicate updates. If the outcome is uncertain, do not retry; send the case to T7 for review.
- **On timeout, exhausted retries, or an error that cannot be retried:** Record the failure or uncertain update status and send the case to T7: Review registration. Do not continue to T6 as if the status was successfully updated.
