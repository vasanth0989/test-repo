# Wire II: stories for Pod 1, by capability

Draft of 2026-12-18, third version. **No new stories and no new points.** All nine stories below are already in our backlog, with the points they carry today. Moving them to Pod 1 changes the assignee, not the total.

## 1. The split by capability

| Capability | Moves to Pod 1 | New stories | New points |
|---|---|---|---|
| Capability 10, Wire II pain.001 Generation | 8 existing stories, 36 points | 0 | 0 |
| Capability 3, Wire Rail to OPF Fulfillment | 1 existing story, 5 points | 0 | 0 |
| Capability 2, OPF API Integration | nothing | 0 | 0 |
| **Total** | **9 existing stories, 41 points** | **0** | **0** |

## 2. The stories to move

| # | Capability | Jira | Title as it is in Jira | Points | Wave | Needs first |
|---|---|---|---|---|---|---|
| 1 | Cap 10 | ENTPMTS-146762 | Sweeper Lambda: put stalled payments back on the path, probe, drain and park | 5 | 1 | the pending index on the transaction table; the Pipe and the queue in dev |
| 2 | Cap 10 | ENTPMTS-145621 | Add the QA environment to the Wire II pipelines and deploy the API, the Submitter and the Sweeper to QA | 5 | 1 | dev deployments working |
| 3 | Cap 10 | ENTPMTS-143585 | Observability for Wire Rail II and automated end-to-end test against the stub | 5 | 1 | the Submitter's call to FIS (ENTPMTS-145337) |
| 4 | Cap 10 | ENTPMTS-146761 | Circuit breaker at the lease for OPF and Turing | 5 | 2 | lease and outcome operations (ENTPMTS-143577) |
| 5 | Cap 10 | ENTPMTS-146763 | Sweeper: path check and regional takeover of sending | 5 | 2 | stories 1 and 4; the Submitter path check (ENTPMTS-146771, ours) |
| 6 | Cap 10 | ENTPMTS-146764 | Operator replay and manual breaker control, with the runbook | 3 | 2 | story 4 |
| 7 | Cap 10 | ENTPMTS-146765 | Alarms for the breaker, the regions, the takeover, parked payments and the Sweeper | 3 | 2 | stories 1, 4 and 5 |
| 8 | Cap 10 | ENTPMTS-146766 | Second region for Wire II and a failover game day in non-production | 5 | 2 | stories 1 to 7 |
| 9 | Cap 3 | ENTPMTS-146770 | Submitter: report the final status to PayX, and handle retries, the dead-letter queue and parked payments | 5 | 2 | the decision on the way back to PayX |

Wave 1 is 15 points: a stuck payment is recovered, everything runs in QA, and the full path is tested there. Wave 2 is 26 points and is not needed for that first run.

Suggested order: stories 1 and 2 in the first January sprint, 3 and 4 in the second, the rest after that.

The dispatch piece (table stream to EventBridge Pipe to the submit queue) is not on this list and needs no story: it belongs to the infrastructure story already in the current sprint (ENTPMTS-143504), which provisions the table and the queues from one repository.

## 3. Small changes to the text, same key and same points

Each story keeps its description and criteria. Only these lines change.

**ENTPMTS-146762, Sweeper Lambda**
- [ ] Add: the Sweeper has its own repository and pipeline and is deployed to dev
- [ ] Add: with no breaker record the breaker counts as closed, so this story does not wait for the circuit breaker
- [ ] Replace "UETR" with the id the API stores a wire under

**ENTPMTS-145621, QA environment**
- [ ] Add: the pipeline files carry the entries still missing from onboarding: logging token, Exchange application secret, encryption secret, on-call service
- [ ] Add: security groups follow the agreed pattern, a narrow group on the load balancer and the standard groups on each service

**ENTPMTS-143585, Observability and end-to-end test**
- [ ] Add: in QA the test starts at the external API and runs through PayX into Wire II
- [ ] Add: a contract test between the PayX integration service and the Wire II API runs in both pipelines
- [ ] Add: test data is made up; no value from a real environment is used

**ENTPMTS-146761, Circuit breaker**
- [ ] Add: the breaker table is created in this story
- [ ] Replace "UETR" with the id the API stores a wire under

**ENTPMTS-146766, Second region**
- [ ] Add: the transaction table and the breaker table are replicated to both regions

**ENTPMTS-146770, Report the final status to PayX**
- [ ] Add at the top: blocked until the way back to PayX is decided; the story builds whichever is chosen
- [ ] Add: the endpoint and credentials are configuration, so a later move to the callback service needs no code change in the flow
- [ ] Do not split it. It moves whole or stays whole

**ENTPMTS-146763, 146764, 146765**: no change.

## 4. What stays with us, all on existing stories

| Capability | Existing stories that stay |
|---|---|
| Capability 10 | API and mapper stories in flight, mapping alignment with FIS (ENTPMTS-145622), end-to-end test in UAT (ENTPMTS-145623) |
| Capability 3 | Detokenise through Turing (ENTPMTS-146769), Submitter path check (ENTPMTS-146771), repeated-submission proof (ENTPMTS-146772), clearing stages in QA (ENTPMTS-143579) |
| Capability 2 | Connectivity, credentials and network path to FIS (ENTPMTS-145333 to 145336) |

## 5. What Pod 1 needs from us before starting

- [ ] A walkthrough of the Wire II design: the API, the table, the Pipe and queue, the Submitter, the Sweeper
- [ ] The design pages and the end-to-end diagram
- [ ] The layout of the transaction record: its key, the dispatch flag, the lease fields and the pending index
- [ ] Access to the Wire II repositories, the infrastructure repository and the dev and QA accounts
- [ ] The stub of the FIS API and how to run it
