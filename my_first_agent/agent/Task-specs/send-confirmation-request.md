# Send confirmation request Task Specification

## Basic Information

- **Task ID:** T2
- **Task name:** Send confirmation request
- **Task type:** Act
- **Task owner:** System

## 1. Task Description

Send a registered student one attendance confirmation request as the CPVC Hackathon approaches. The request asks whether the student still plans to attend and includes a response deadline. The response, or lack of a response by the deadline, determines the next step in the workflow.

## 2. Inputs

### Input 1

- **Input name:** Recorded registration
- **Contents and format:** A structured registration record containing the registration identifier and the contact information needed to send the request.
- **Source:** T1: Record registration.

### Input 2

- **Input name:** Confirmation request details
- **Contents and format:** The approved message, event information, response method, scheduled send time, and response deadline.
- **Source:** CPVC organizer or event planning information.

- **If a required input is missing or invalid:** Do not send the request. Record the problem and send the case to T7: Review registration for organizer review.

## 3. Outputs

### Output 1

- **Output name:** Confirmation request
- **Contents and format:** A message asking whether the student plans to attend, with event information, a response method, and the response deadline. The task record includes the registration identifier and sending status.
- **Next task or recipient:** The registered student; the sending status is available to D1: Did the student respond by the deadline?
- **Complete when:** The messaging system confirms that the request was sent and the sending status is recorded.

### Output 2

- **Output name:** Confirmation request exception
- **Contents and format:** A record containing the registration identifier, the problem encountered, and the request's sending status if known.
- **Next task or recipient:** T7: Review registration.
- **Complete when:** The issue is documented and available to the CPVC organizer for review.

## 4. Planned Tools

### Tool 1

- **Tool name:** `send_confirmation_request`
- **Input:** Recorded registration; Confirmation request details.
- **Output:** Confirmation request or Confirmation request exception.
- **Implementation Route:** Web API calls.
- **Integration approach:** Direct integration.
- **Role in this task:** Send the approved attendance confirmation request using the student's recorded contact information and record the sending result.
- **Task timeout:** 30 seconds per task run.
- **Maximum retries:** 1
- **Retry only when:** A temporary error occurs and the messaging system confirms the request was not sent. Use the same unique request identifier on the retry to prevent duplicate messages. If the sending outcome is uncertain, do not resend; send the case to T7 for review.
- **On timeout, exhausted retries, or an error that cannot be retried:** Record the failure or uncertain sending status and send the case to T7: Review registration. Do not proceed as if the student received the request.
