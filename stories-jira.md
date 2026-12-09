# Sprint 26.4.6: stories to pick and what to change

No new stories. Every piece of work below reuses a story that is already on the board or in the backlog.

## Plan

| Who | Story | Points now | Points after | What to do |
|---|---|---|---|---|
| Vasanth | ENTPMTS-143578 | 5 | 5 | Update content, pull into 26.4.6 |
| Vasanth | ENTPMTS-143577 | 5 | 5 | Update content, pull into 26.4.6 |
| Vasanth | ENTPMTS-145622 | 5 | 3 | Update content, assign, pull into 26.4.6 |
| Kaushik | ENTPMTS-146767 | 3 | 1 | Update content, close in 26.4.5 |
| Kaushik | ENTPMTS-143504 | 5 | 5 | Update content, assign, pull into 26.4.6 |
| Kaushik | ENTPMTS-143505 | 5 | 3 | Update content, assign, pull into 26.4.6 |
| Kaushik | ENTPMTS-146048 | 2 | 2 | Carry forward as it is |
| Tejaswi | ENTPMTS-146351 | 3 | 3 | Carry forward as it is |
| Tejaswi | ENTPMTS-145624 | 3 | 5 | Update content, assign, pull into 26.4.6 |
| Tejaswi | ENTPMTS-145337 | 3 | 3 | Update content, assign, pull into 26.4.6 |

Totals for 26.4.6: Vasanth 13, Kaushik 10, Tejaswi 11. Sprint 34.

Changed after the refinement: ENTPMTS-145622 is in the sprint as the FIS mapping story (3 points), and ENTPMTS-143504 and ENTPMTS-143505 now say which AWS account is used for dev and for QA.

---

## Vasanth

### ENTPMTS-143578 (5 points, unchanged)

**Title**
Accept and validate a wire payment in the Bank Wire Rail II API against the agreed request contract

**Description**
The request contract between the PayX integration service and the Bank Wire Rail II API is agreed: a payment block, the saga type, an exchange object in one of three shapes (customer wire, bank wire, drawdown) and an optional addendum. This story brings the API to that contract. The API checks every rule of the validation mapping, applies the addendum, refuses a broken request with a named code and stores an accepted one once.

Not in this story: reporting the outcome back to PayX, and a resend that carries a changed addendum.

**Acceptance criteria**
```
[ ] POST accepts the agreed request for a customer wire, a bank wire and a drawdown and answers 202 with the received timestamp
[ ] Every rule of the validation mapping is checked in one validation class; a broken request gets 400 or 422 with the named code and one line per broken rule, with no field value in it
[ ] The addendum override keys are applied to the payment before it is validated and stored
[ ] A repeat of the same exchange object id gets the first answer again and stores nothing new
[ ] An accepted payment is stored through the transaction record code with the account numbers still tokenised
[ ] Unit tests cover each rule, the three wire types, the addendum and the repeat; the Postman collection matches the contract
```

### ENTPMTS-143577 (5 points, unchanged)

**Title**
Lease and outcome operations of the Bank Wire Rail II API, used by the Submitter for one send attempt

**Description**
Only one worker may send a wire at a time, and every attempt must leave a result. The Bank Wire Rail II API owns the payment record, so the Submitter asks it for the lease before it sends and reports the outcome afterwards. This story builds those two operations on the API and makes the Submitter use them in place of its stand-in, so the path from queue message to recorded outcome can be run and tested on a developer machine.

Not in this story: the call to FIS itself (ENTPMTS-145337), the Sweeper, and the circuit breaker.

**Acceptance criteria**
```
[ ] The lease operation grants the lease to one caller with an expiry, using a conditional write; a second caller gets the named refusal while the lease is held
[ ] The lease answer carries the stored payment the Submitter needs, with the account numbers still tokenised
[ ] A lease that has expired can be taken again, and a payment already in a final state is refused
[ ] The outcome operation records the result of the attempt and moves the payment to its next state; it is accepted from the lease holder only and a repeat of the same outcome changes nothing
[ ] The Submitter calls both operations through its Wire Rail II client: lease, generate the request, record the outcome
[ ] Unit tests cover grant, refusal, expiry, final state and the repeat; the path runs locally against a local DynamoDB
```

### ENTPMTS-145622 (5 points to 3)

**Title**
Confirm the wire message mapping with FIS for each wire type and align the request with the FIS samples

**Description**
The request sent to the OPF API has to match what FIS expects for a customer transfer, a bank transfer and a drawdown. Today a batch component on the FIS side builds these messages, so any rule it applies by channel has to be known before the API route replaces it. This story compares what the mapping library produces with the FIS samples, takes the mapping questions and the technical set-up into the working sessions with FIS, and applies the answers received in the sprint. It is 3 points because it closes on the comparison and on the answers received, not on FIS answering everything.

**Acceptance criteria**
```
[ ] The generated request for a customer transfer, a bank transfer and a drawdown is compared field by field with the FIS sample requests, and every difference is listed
[ ] The mapping questions are sent to FIS ahead of the working session, including whether the component that builds the messages today applies any rule by channel
[ ] A mapping working session is held with FIS and each answer is recorded against its question in one tracking sheet
[ ] The technical set-up FIS needs is confirmed and listed: contract id, applications, and the identifiers in the business application header
[ ] An answer that changes the message is applied in the mapping library with a test
[ ] Questions still open at the end of the sprint are listed with who owes the answer
```

---

## Kaushik

### ENTPMTS-146767 (3 points to 1, close in 26.4.5)

**Title**
Submit queue and dead-letter queue for Wire II: queue settings and where the infrastructure is built

**Description**
The work on the submit queue and its dead-letter queue showed that the queues should not be created from a repository of their own. The DynamoDB table and the queues are to be provisioned together from one Wire II infrastructure repository. This story closes on that finding and on the queue settings; the provisioning itself is ENTPMTS-143504.

**Acceptance criteria**
```
[ ] The settings of the submit queue and the dead-letter queue are written down: names, visibility timeout, receive count before the dead-letter queue, retention and encryption
[ ] The decision to provision the table and the queues from one infrastructure repository is recorded on the story with the reason
[ ] ENTPMTS-143504 is linked as the story that provisions them
```

**Comment to add**
Reduced from 3 to 1. The queues are not created under this story: the table and the queues are provisioned together from one infrastructure repository under ENTPMTS-143504. This story keeps the queue settings and the decision.

### ENTPMTS-143504 (5 points, unchanged)

**Title**
Provision the Wire II infrastructure from one repository: DynamoDB table, submit queue and dead-letter queue under the Wire II ASV

**Description**
The Bank Wire Rail II API writes the payment to a DynamoDB table and hands it to the Submitter through a queue. The table used so far was provisioned under another ASV. This story creates one infrastructure repository for Wire II with a common pipeline that provisions the table, the submit queue and the dead-letter queue under the Wire II ASV. Dev goes to the shared dev account; the new Wire II accounts are used from QA onwards.

**Acceptance criteria**
```
[ ] One infrastructure repository for Wire II exists with one pipeline for the table and the queues, under the Wire II ASV
[ ] The pipeline creates the DynamoDB table in the shared dev account with the keys and indexes the transaction record code uses; the services no longer use the table under the old ASV
[ ] The pipeline creates the submit queue and the dead-letter queue in dev with the agreed settings and the redrive policy between them
[ ] The API role can write to the table and send to the queue; the Submitter role can read from the queue and read and update the table; nothing wider
[ ] Table and queue names reach the services as configuration per environment, with no secret in the repository
[ ] The Wire II QA account is a second target by configuration only, and the README says how to run the pipeline for each account
```

### ENTPMTS-143505 (5 points to 3)

**Title**
Pipeline and dev deployment of the Bank Wire Rail II API: a POST stores the payment in DynamoDB in dev

**Description**
The mapping library already builds and publishes through its pipeline. What is left of this story is the API: build it, deploy it to the shared dev account and prove that a request sent from a developer machine ends as a record in the DynamoDB table in dev. The API also gets its DNS name, pointed at the dev load balancer for now, so that it can be registered in Exchange and the PayX integration service can start calling it; the name is re-pointed when the service reaches QA. It is 3 points because the library half is done.

**Acceptance criteria**
```
[ ] The pipeline builds the Bank Wire Rail II API, runs its tests and deploys it to the shared dev account under the Wire II ASV
[ ] The health check of the deployed service answers
[ ] A POST sent from Postman to the dev endpoint with a made-up payment is answered with 202
[ ] The record for that payment is in the DynamoDB table in dev, with the account numbers tokenised
[ ] The DNS name of the API is created and points at the dev load balancer, ready for the Exchange registration
[ ] The Postman request and the steps to run it are in the repository README
```

### ENTPMTS-146048 (2 points)
Carry forward as it is. Still waiting on the approval of the external endpoint.

---

## Tejaswi

### ENTPMTS-146351 (3 points)
Carry forward as it is. Waiting for the new components to appear before the entitlements can be requested.

### ENTPMTS-145624 (3 points to 5)

**Title**
Deploy the Wire II Submitter to dev under the Wire II ASV and reach the FIS stub in WireMock Cloud

**Description**
The Submitter builds in Jenkins but is not deployed, and its service files still point at the PIE ASV. This story moves it to the Wire II ASV, deploys it to the dev account as a Fargate service and proves that the deployed service can call the FIS stub held in WireMock Cloud. It grows from 3 to 5 because it now carries the first deployment as well as the ASV move.

**Acceptance criteria**
```
[ ] The Submitter's service and pipeline files name the Wire II ASV and the dev account; nothing points at the PIE ASV
[ ] The pipeline builds the Submitter and deploys it to dev as a Fargate service
[ ] The health check of the deployed service answers
[ ] The deployed service calls the FIS stub in WireMock Cloud and gets the stubbed answer; the stub URL is configuration
[ ] The outbound path from the dev account to WireMock Cloud is in place, with any approval it needed noted on the story
[ ] The README says how to deploy and how to point the service at the local stub or the cloud stub
```

### ENTPMTS-145337 (3 points, unchanged)

**Title**
OPF API client in the Wire II Submitter: send the generated request to the FIS stub and read the answer

**Description**
The Submitter now produces the FIS JSON request from the stored payment with the mapping library. The service already holds a first FIS client and WireMock stubs. This story joins the two: the client sends the request the generation step produces, and the stubs are brought in line with that request. The branch that wires in the library is the reference.

Not in this story: the lease on the payment, recording the outcome, and the call to the real FIS sandbox.

**Acceptance criteria**
```
[ ] The Submitter sends the request built by the generation step to the OPF Payment Initiation endpoint with the required headers: access token, idempotency key, and a new uuid for each attempt
[ ] Base URL, credentials and timeouts are configuration per environment; nothing is hard-coded
[ ] Run locally, a customer wire, a bank wire and a drawdown each get the accepted answer from the WireMock stub, and the stub's request matching agrees with what the mapping library produces
[ ] The same stubs are in WireMock Cloud and the run works against them with a change of configuration only
[ ] Accepted, rejected, timeout and server error answers each map to a named outcome; nothing of the payment is logged outside the local profile
[ ] Unit tests cover each outcome
```

---

## For today: ENTPMTS-145619 (Kaushik, in review)

The story still reads as an onboarding and deployment story. What was done is the Turing access. Suggested text:

**Title**
Turing access for the Wire II services

**Acceptance criteria**
```
[ ] Access to the Turing API is granted on the Wire II application, which covers the Bank Wire Rail II API and the Submitter
[ ] A token is obtained and a de-tokenise call is shown to work in dev
[ ] It is recorded on the story that the Submitter needs no registration of its own for Turing
[ ] The deployment of the Submitter to dev is moved to ENTPMTS-145624
```
