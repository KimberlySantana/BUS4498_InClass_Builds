# Update attendance estimate Task Specification

## Basic Information

- **Task ID:** T6
- **Task name:** Update attendance estimate
- **Task type:** Act
- **Task owner:** System

## 1. Task Description

Update the CPVC Hackathon attendance planning estimate using students' recorded attendance statuses and approved likelihood estimates. Count each confirmed student as one expected attendee and each student who said they cannot attend as zero. For a non-responding student, use the numeric attendance likelihood supplied by T5 or approved by an organizer.

Add these values to produce the estimated attendance total. Keep the unrounded total in the record and display a total rounded to the nearest whole student for planning food, drinks, and swag.

## 2. Inputs

### Input 1

- **Input name:** Attendance planning records
- **Contents and format:** Structured records containing each registration identifier, current attendance status, and, for a non-responder, the numeric attendance likelihood to use.
- **Source:** T3: Mark confirmed attendance; T4: Mark unlikely attendance; T5: Apply historical attendance estimate; and T7: Review registration.

### Input 2

- **Input name:** Organizer decision
- **Contents and format:** When a case required review, a structured decision containing the registration identifier, approved status or numeric likelihood, and decision date.
- **Source:** T7: Review registration.

- **If a required input is missing or invalid:** Do not treat the affected record as a completed estimate. Document the missing or invalid information and send the case to T7: Review registration. Do not present the affected update as successful.

## 3. Outputs

### Output 1

- **Output name:** Updated attendance estimate
- **Contents and format:** A structured planning record containing the unrounded and rounded estimated attendance totals, the time of the update, and the statuses and numeric likelihoods used in the calculation.
- **Next task or recipient:** CPVC organizers responsible for planning food, drinks, and swag.
- **Complete when:** The updated estimate is saved and available to organizers.

### Output 2

- **Output name:** Attendance estimate exception
- **Contents and format:** A record containing the affected registration identifier if available, the missing or invalid information, and the update status if known.
- **Next task or recipient:** T7: Review registration.
- **Complete when:** The issue is documented and available to the CPVC organizer for review.

## 4. Planned Tools

### Tool 1

- **Tool name:** `update_attendance_estimate`
- **Input:** Attendance planning records; Organizer decision when applicable.
- **Output:** Updated attendance estimate or Attendance estimate exception.
- **Implementation Route:** Database queries and functions/scripts.
- **Integration approach:** Direct integration.
- **Role in this task:** Read the current planning records, calculate the estimated total using the stated rules, and save the updated estimate.
- **Task timeout:** 30 seconds per task run.
- **Maximum retries:** 1
- **Retry only when:** A temporary database or processing error occurs and the system confirms that the update was not saved. Check the saved estimate before retrying to avoid applying an update twice. If the outcome is uncertain, do not retry; send the case to T7 for review.
- **On timeout, exhausted retries, or an error that cannot be retried:** Record the failure or uncertain update status and send the case to T7: Review registration. Do not report that the estimate was updated successfully.
